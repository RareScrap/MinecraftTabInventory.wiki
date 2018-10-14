Добро пожаловать на страницу документации библиотеки MinecraftTabInventory!

## Быстрый старт
Чтобы добавить в ваш мод поддержку инвентарей со вкладками, вам нужно сделать несколько простых вещей:
1. Наследуйте Container вашего инвентаря от класса [TabContainer](https://github.com/RareScrap/MinecraftTabInventory/blob/master/src/api/java/ru/rarescrap/tabinventory/TabContainer.java).
2. Наследуйте GuiContainer вашего инвентаря от [TabGuiContainer](https://github.com/RareScrap/MinecraftTabInventory/blob/master/src/api/java/ru/rarescrap/tabinventory/TabGuiContainer.java).
3. В время init фазы загрузки вашего мода вызовите `[NetworkUtils#registerMessages()](https://github.com/RareScrap/MinecraftTabInventory/blob/c150f7446f4abd96af4dad09cc3ceb821d7cf763/src/api/java/ru/rarescrap/tabinventory/network/NetworkUtils.java#L23)`