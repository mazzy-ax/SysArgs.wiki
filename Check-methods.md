**Check** методы возвращают `boolean`, не бросают исключений.

| Метод | Условие |
|-------|----------|
| checkCallerType | Тип вызвавшего объекта является потомком указанного типа? |
| checkEnumType | Тип перечисления совпадает с указанным? |
| checkRecord | Метод `args.record()` возвращает существующую запись `recId != 0` в указанной таблице? |
| checkTable | Таблица совпадает с указанной? |

### Пример использования

```java
public static void main(Args args)
{
    if( SysArgs::checkCallerType(args, classnum(FormRun)) && SysArgs::checkRecord(args, tablenum(ProdTable)) )
    {
        ...
```