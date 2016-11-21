Предполагается реализация пульта в трех режимах:

*    1. **Level 1**: Низкоуровневые команды (Управление пинами)
*    2. **Level 2**: Команды среднего уровня (Управление моторами)
*    3. **Level 3**: Высокоуровневые команды (Установка позиции, угла, поворота, скорости ...)

Ниже представлен формат данных. В процессе реализации может меняться!

**Level 1**:
DigitalWrite:
	Pin int
	Value bool

AnalogWrite:
	Pin int
	Value int
	
**Level 2**:
SetMotorsSpeed:
	Motor1Speed float
	Motor2Speed float
	Motor3Speed float
	...
	Motor6Speed float

**Level 3**:
SetPosition:
	Position float //depth
	
SetRotation
	CoordinateSystem enum
	RotationX float
	RotationY float
	RotationZ float
	
SetAngleSpeed
	CoordinateSystem enum
	AngleSpeed float
	AxisX float
	AxisY float
	AxisZ float
	
SetSpeed 
	CoordinateSystem enum
	SpeedX float
	SpeedY float
	SpeedZ float
