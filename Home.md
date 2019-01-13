[project]:https://github.com/mazzy-ax/SysArgs
[license]:https://github.com/mazzy-ax/SysArgs/blob/master/LICENSE

[SysArgs][project] &ndash; это набор статических методов на языке X++ для класса SysArgs в [Microsoft Dynamics AX 2009](ax2009), [Microsoft Dynamics AX 2012](ax2012) и [Axapta 4.0](ax4).

## get*

**get** методы возвращают требуемое значение или бросают исключение

| Метод | Описание |
|-------|----------|
| getCallerFormName | возвращает имя формы, которая сделала вызов и передала аргументы. Бросает исключение, если вызвавший объект не является потомком `FormRun` |
| getEnum | возвращает `enum` из аргументов. Бросает исключение, если `enum` в аргументах не совпадает с указанным |
| getEnumDefault | возвращает `enum` из аргументов. Но если `enum` в аргументах не совпадает с указанным, то возвращает значение по-умолчанию |
| getMarkedRecIds | возвращает контейнер с `RecId` записей, которые отметил пользователь на датасорсе в форме, которая сделала вызов и передала аргументы. Бросает исключение, если tableId в датасорсе не совпадает с указанным |
| getRecord | возвращает запись, которую передали через аргументы. Бросает исключение, если tableId в датасорсе не совпадает с указанным |

## check* 

**check** методы возвращают `boolean`, не бросают исключений

| Метод | Условие |
|-------|----------|
| checkCallerType | Тип вызвавшего объекта является потомком указанного типа? |
| checkEnumType | Тип перечисления совпадает с указанным? |
| checkRecord | Метод `args.record()` возвращает существующую запись `recId != 0` в указанной таблице? |
| checkTable | Таблица совпадает с указанной? |

## assert*

**assert** методы ничего не возвращают. бросают исключение, если в аргументах не подходящие параметры.

| Метод | Должно быть |
|-------|----------|
| assertCallerFormName | Вызвавший объект должен являться потомком `FormRun` и название формы совпадает с указанным. Иначе бросает исключение | 
| assertCallerType | Вызвавший объект должен являться потомком указанного класса. Иначе бросает исключение | 
| assertEnumType | Тип `enum` в аргументах должен совпадать с указанным. Иначе бросает исключение | 
| assertFormDatasource | Переданная запись должна находиться в датасорсе. Иначе бросает исключение | 
| assertRecord | Переданная запись должна существовать в базе данных `recId != 0`. Иначе бросает исключение | 
| assertTable | Переданная запись должна быть из указанной таблицы. Иначе бросает исключение | 

## Пример 1

### Стало
```java
reqTrans = SysArgs::chechRecords(args, reqTrans.TableId);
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
SysArgs::assertCallerType(args, classnum(FormRun)); // добавлена проверка, что вызвали из формы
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
