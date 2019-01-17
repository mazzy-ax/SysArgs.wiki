**Assert** методы ничего не возвращают. Бросают исключение, если в аргументах не подходящие параметры или args не инициализирован.

Assert методы - это статические методы, в отличие от [Ensure methods](https://github.com/mazzy-ax/SysArgs/wiki/Ensure-methods).

| Метод | Должно быть |
|-------|----------|
| assertCallerFormName | Вызвавший объект должен являться потомком `FormRun` и название формы совпадает с указанным. Иначе бросает исключение | 
| assertCallerType | Вызвавший объект должен являться потомком указанного класса. Иначе бросает исключение | 
| assertEnumType | Тип `enum` в аргументах должен совпадать с указанным. Иначе бросает исключение | 
| assertFormDatasource | Переданная запись должна находиться в датасорсе. Иначе бросает исключение | 
| assertTable | Переданная запись должна быть из указанной таблицы. Иначе бросает исключение | 
| assertRecordExists | Переданная запись должна существовать в базе данных `recId != 0`. Иначе бросает исключение | 

### Пример использования 

```java
public static void main(Args args)
{
    ProdTable prod;
;
    SysArgs::assertCallerType(args, classnum(FormRun));
    prod = SysArgs::getRecord(args, tablenum(ProdTable));
    ...
```