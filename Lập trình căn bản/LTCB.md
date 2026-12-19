# LTCB
## Source code
```c
#include<stdio.h>
#include<stdlib.h>
#include<string.h>
void setup() {
	setvbuf(stdin, NULL, _IONBF, 0);
	setvbuf(stdout, NULL, _IONBF, 0);
	setvbuf(stderr, NULL, _IONBF, 0);
}
struct sinhVien {
    char *name;
    unsigned int age;
    float score;
    struct sinhVien *next;
};
typedef struct sinhVien sinhVien;
int my_read(char buf[],unsigned int size){
    int len ,i ;
    len = read(0,buf,size) ;
    for(i =0 ;i<len;i++){
        if(buf[i]=='\n'){
            buf[i] = NULL ;
        }
    }
    return len ;
}
void menu() {
    puts("1. Add student");
    puts("2. Print student");
    puts("3. Delete student");
    puts("4. Exit");
    printf("> ");
}

sinhVien *makeSV() {
    sinhVien *newSV = (sinhVien*)malloc(sizeof(sinhVien));
    unsigned int size ;
    printf("Size name: ");
    scanf("%u",&size) ;
    newSV->name = malloc(size);
    printf("Name: ");
    my_read(newSV->name,0x1337) ;
    printf("Age: ");
    scanf("%u", &newSV->age);
    printf("Score: ");
    scanf("%f", &newSV->score);
    getchar();
    newSV->next = NULL;
    return newSV;
}

void add(sinhVien** top) {
    sinhVien* newnode = makeSV();
    if (*top == NULL) {
        *top = newnode;
    } else {
        sinhVien* tmp = *top;
        while (tmp->next != NULL) {
            tmp = tmp->next;
        }
        tmp->next = newnode;
    }
}

void show(sinhVien* top) {
    unsigned int idx = 0;
    puts("$$$$$ KCSC SCORE $$$$$");
    while (top != NULL) {
        printf("ID: %d\nNAME: %s\nAGE: %d\nSCORE: %.2f\n\n", idx, top->name, top->age, top->score);
        top = top->next;
        idx++;
    }
    puts("$$$$$$$$$$$$$$$$$$$$$$");
}

void delete(sinhVien **head, unsigned int idx) {
    if (*head == NULL) {
        printf("List is empty. Cannot delete.\n");
        return;
    }
    sinhVien *temp = *head;
    if (idx == 0) {
        *head = temp->next; 
        free(temp->name);
        free(temp);
        printf("Successfull.\n");
        return;
    }
    sinhVien *prev = NULL;
    for (unsigned int i = 0; i < idx; i++) {
        if (temp == NULL) {
            printf("Invalid index.\n");
            return;
        }
        prev = temp;
        temp = temp->next;
    }
    if (temp == NULL) {
        printf("Invalid index.\n");
        return;
    }
    prev->next = temp->next;
    free(temp->name);
    free(temp);
    printf("Successfull.\n");
}

int main() {
    setup();
    puts("Welcome to KCSC Score !!!");
    sinhVien *head = NULL;
    unsigned int choice;
    while (1) {
        menu();
        scanf("%u", &choice);
        getchar(); 
        switch (choice) {
            case 1:
                add(&head);
                break;
            case 2:
                show(head);
                break;
            case 3:
                printf("Index: ");
                scanf("%u", &choice);
                getchar(); 
                delete(&head,choice);
                break;
            case 4:
                exit(0);
            default:
                puts("Invalid choice.");
                break;
        }
    }
}

```
## Bug

Bug của bài này khá là cơ bản khi nó yêu cầu chúng ta nhập size name và malloc với cái size đó nhưng thay vì cho ta nhập name với đúng cái size ta yêu cầu thì nó lại read vào 0x1337 byte -> Heap overflow
## How to solve
Đọc sơ qua code thì ta thấy bài này hoạt động theo cơ chế trường next.Nghĩa là user đầu tiên được tạo ra sẽ là head;các user sau sẽ được các user tạo trước lưu ptr vào trường next.
```
Ví dụ: Tạo 3 user lần lượt là user 1,user, user 2 và user 3.Thì user 1 sẽ là head và struct của một user sẽ có 8 byte trường next dùng để lưu ptr của user được tạo sau user đó nên trường next của user 1 sẽ lưu ptr trỏ đến user 2.Tương tự như vậy next của user 2 cũng sẽ lưu ptr trỏ đến user 3.Còn user 3 vì chưa có user nào tạo sau nên trường next của nó sẽ là 0
```
Bài có 3 hàm chính là add, delete và show và cả 3 hàm đều hoạt động dựa trên cơ chế trường next.Add sẽ thêm ptr vào trường next, show sẽ hiện tất cả thông tin của các user ra cùng 1 lần và nó hoạt động bằng cách in ra user head ra đầu tiên rồi vào trường next rồi tiếp tục in ra đến khi nào gặp next là null thôi; delete sẽ dựa vào next để xác định được user được yêu cầu xóa là user nào và khi xóa thì cũng ngắt đứt trường next để cho ptr trỏ đến user đấy không còn nữa
- Bài thì không có hàm edit nên ta không thể tạo 1 lúc nhiều chunk rồi chọn edit mấy cái chunk trên đầu để nhập cho heap overflow xuống dưới được. Mà ta có sẽ có một cách khác là ta cũng tạo 1 lần nhiều user rồi free cái user phía trên rồi tạo một user khác với cùng size name, thì lúc này user mới sẽ được khởi tạo tại vị trí của user nằm phía trên và giờ chỉ cần heap overflow xuống dưới thôi
- Giờ đầu tiên cần phải leak libc trước thì mình sẽ tạo 2 user, user đầu có name size là 1048; mục đích là khi free user 1 thì chunk chứa name sẽ được vào unsorted bins và nếu mình malloc thì nó sẽ cắt từ unsorted bins ra và nó cũng sẽ kèm theo libc
## Solution

