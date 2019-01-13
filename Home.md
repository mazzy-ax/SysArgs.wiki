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
* checkEnumType
* checkRecord
* checkTable

[Assert methods](https://github.com/mazzy-ax/SysArgs/wiki/Assert-methods) ничего не возвращают. Бросают исключение, если в аргументах не подходящие параметры.

* assertCallerFormName
* assertCallerType
* assertEnumType
* assertFormDatasource
* assertRecord
* assertTable

## Пример 1

### Стало
```java
reqTrans = SysArgs::getRecord(args, reqTrans.TableId);
```

### Вместо
```java
if (args.dataset() == tablenum(ReqTrans) && args.record().RecId)
    reqTrans = args.record();
else
    throw error(Error::missingFormActiveBuffer(element.name()));
```

## Пример 2

### Стало
```java
SysArgs::assertCallerType(args, classnum(FormRun)); // пропустит дальше, только если вызвали из формы. Иначе бросит исключение.
if( SysArgs::checkRecord(args.caller().args(), tablenum(ProdTable)) )
{
    ...
```

### Вместо
```java
callerForm = args.caller(); // нет проверки, что вызвали из формы
if (callerForm && callerForm.args() && callerForm.args().dataset() == tablenum(ProdTable) && callerForm.args().record().RecId)
{
    ...
```
