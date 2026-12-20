@startuml
left to right direction

actor "Сотрудник отдела настройки" as SetupEmployee
actor "Бухгалтер" as Accountant
actor "Сотрудник основного склада" as WarehouseEmployee
actor "Специалист отдела настройки" as SetupSpecialist
actor "Монтажный специалист" as Installer

rectangle "Процесс складского учёта оборудования" {

    usecase "Принять оборудование\nот поставщика" as UC1
    usecase "Оформить поступление\nв 1С" as UC2
    usecase "Настроить и проверить\nоборудование" as UC3
    usecase "Создать накладную\nна перемещение в 1С" as UC4
    usecase "Проверить и подписать\nнакладную" as UC5
    usecase "Передать подписанную\nнакладную в бухгалтерию" as UC6
    usecase "Провести накладную\nв 1С" as UC7
    usecase "Получить оборудование\nдля монтажа" as UC8
}

SetupEmployee -- UC1
Accountant -- UC2
SetupSpecialist -- UC3
Accountant -- UC4
WarehouseEmployee -- UC5
WarehouseEmployee -- UC6
Accountant -- UC7
Installer -- UC8

@enduml