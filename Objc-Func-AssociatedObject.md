> [[Objc]]

동적 프로퍼티 할당/해제
========================================

```objc
id   objc_getAssociatedObject(id object, const void *key);
void objc_setAssociatedObject(id object, const void *key, id value, objc_AssociationPolicy policy);
void objc_removeAssociatedObjects(id object);
```


천천히 하제..


### `objc_AssociationPolicy`
*  OBJC_ASSOCIATION_ASSIGN
*  OBJC_ASSOCIATION_COPY
*  OBJC_ASSOCIATION_COPY_NONATOMIC
*  OBJC_ASSOCIATION_RETAIN
*  OBJC_ASSOCIATION_RETAIN_NONATOMIC