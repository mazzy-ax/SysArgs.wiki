[project]:https://github.com/mazzy-ax/SysArgs
[license]:https://github.com/mazzy-ax/SysArgs/blob/master/LICENSE

**SysArgs** &ndash; это набор статических методов на языке X++ для класса [SysArgs][project] в [Microsoft Dynamics AX 2009](ax2009), [Microsoft Dynamics AX 2012](ax2012) и [Axapta 4.0](ax4).

[Get methods](https://github.com/mazzy-ax/SysArgs/wiki/Get-methods) возвращают требуемое значение или бросают исключение

* getCallerFormName
* getEnum
* getEnumDefault
* getMarkedRecIds
* getRecord

[Check methods](https://github.com/mazzy-ax/SysArgs/wiki/Check-methods) возвращают `boolean`, не бросают исключений

* checkCallerType
* checkEnum
* checkEnumType
* checkFormDatasource
* chackParm
* checkRecord
* checkRecordExists
* checkRecordTableIds

[Assert methods](https://github.com/mazzy-ax/SysArgs/wiki/Assert-methods) ничего не возвращают. Бросают исключение, если в аргументах не подходящие параметры. Статические методы.

* assertCallerFormName
* assertCallerType
* assertEnum
* assertEnumType
* assertFormDatasource
* assertParm
* assertRecord
* assertRecordExists
* assertRecordTableIds

[Ensure methods](https://github.com/mazzy-ax/SysArgs/wiki/Ensure-methods) возвращают исходный args, что позволяет записывать цепочку ensure методов при инициализации переменных. Бросают исключение, если в аргументах не подходящие параметры. Методы объекта.

* ensureCallerFormName
* ensureCallerType
* ensureEnum
* ensureEnumType
* ensureFormDatasource
* ensureParm
* ensureRecord
* ensureRecordExists
* ensureRecordTableIds

## Пример 1

Стало:

```java
reqTrans = SysArgs::getRecord(args, reqTrans.TableId);
```

Вместо:

```java
if (args.dataset() == tablenum(ReqTrans) && args.record().RecId)
    reqTrans = args.record();
else
    throw error(Error::missingFormActiveBuffer(element.name()));
```

## Пример 2

Стало:

```java
SysArgs::assertCallerType(args, classnum(FormRun)); // пропустит дальше, только если вызвали из формы. Иначе бросит исключение.
if( SysArgs::checkRecord(args, tablenum(ProdTable)) )
{
    ...
```

Вместо:

```java
if (args && args.caller() && args.dataset() == tablenum(ProdTable) && args.record().RecId)
{
    // проверили, что есть вызвавший класс. нет проверки, что вызвали именно из формы
    ...
```

## Пример 3 для ax2012

Стало:

```java
public static void main(Args args)
{
    ProdTable prod = args.ensureCallerType(classnum(FormRun)).getRecord(tablenum(ProdTable));
    ...
```

Вместо:

```java
public static void main(Args args)
{
    ProdTable prod;

    if (args && args.caller() && args.dataset() == tablenum(ProdTable) && args.record().RecId)
    {
        prod = callerForm.args().record();
        ...
```