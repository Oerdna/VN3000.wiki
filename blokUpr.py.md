Драйвер, который осуществляет взаимодействие между программой и шиной CAN. Данный драйвер формирует сообщения для отправки и получает объект: bus-can, через который он и осуществляет отправку сообщений.

Вызов метода сопровождается отправкой `CAN` сообщения, которое меняет состояние установки. Методы:

**Переключить клапан**
```Python
def set_valve(VE: str, state: bool)
```
- str: `“VE1”`, `“VE2”`, `“VE3”`.
- state: `True` - Вкл, `False` - Выкл.

**Включить/выключить звук**
```Python
def set_sound(state: bool):
```
- state: `True` - Вкл, `False` - Выкл.

**Включить/выключить ПМИ-51**
```Python
def set_sensor_PG(state: bool):
```
- state: `True` - Вкл, `False` - Выкл.

**Включить/выключить натекание газа**
```Python
def set_gas_inlet(name: str, state: bool, value: int = 0):
```
- name: `"ZQ1"`, `"ZQ2"`.
- state: `True` - Вкл, `False` - Выкл.
- value: `int` 0: 255.

**Запросить текущее состояние установки**
```Python
def get_states():
```

**Запросить измерения**
```Python
def get_measurements():
```