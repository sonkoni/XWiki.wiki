함수포인터를 구조체 멤버로 사용하기
====================
```c
== 선언 ==
struct 구조체이름 {
    반환갑자료형 (*함수포인터이름)(매개변수형1, 매개변수형2, ...);
};

== 접근 ==
    변수.함수포인터(매개변수1, 매개변수2, ...);
```
```c
#include <stdio.h>

int Add(int a, int b) {
    return a + b;
}

struct Calc {
    int (*fp)(int, int);    // 구조체 내부에 함수포인터 멤버 선언
};

int main(int argc, char *argv[]) {
    struct Calc cc;
    cc.fp = Add;                       // 구조체 내부의 멤버에 함수 할당
    printf("=> %d\n", cc.fp(10, 20));  // 접근
    return 0;
}
// => 30
```

이런 형태는 C에서 객체지향을 흉내내기 위해 굉장히 많이 쓰인다.

```c
struct block_device_operations {
    int (*open) (struct block_device *, fmode_t);
    void (*release) (struct gendisk *, fmode_t);
    int (*rw_page)(struct block_device *, sector_t, struct page *, int rw);
    int (*ioctl) (struct block_device *, fmode_t, unsigned, unsigned long);
    int (*compat_ioctl) (struct block_device *, fmode_t, unsigned, unsigned long);
    long (*direct_access)(struct block_device *, sector_t, void **, unsigned long *pfn, long size);
    unsigned int (*check_events) (struct gendisk *disk, unsigned int clearing);
    int (*media_changed) (struct gendisk *);
    void (*unlock_native_capacity) (struct gendisk *);
    int (*revalidate_disk) (struct gendisk *);
    int (*getgeo)(struct block_device *, struct hd_geometry *);
    void (*swap_slot_free_notify) (struct block_device *, unsigned long);
    struct module *owner;
};
```