# Настройка сети ОС.

1. Зададим название машины вида user-1. 
    Для измения имени хоста в современных версиях Debian (systemd) используется команда hostnamectl:
     * ```sudo hostnamectl set-hostname <hostname>```
     * ```hostnamectl status | grep "Static hostname"``` - убедимся, что имя применилось.
     <img src="img/0.png">
2. Установление временной зоны:
    Управление временем также осуществляется через timedatectl. Сначала можно посмотреть список доступных зон, а затем установить нужную. Для примера используется московское время.
    * ```sudo timedatectl list-timezones``` - список всех временных зон.
    * ```sudo timedatectl set-timezone Europe/Moscow``` - установить временную зону.
    * ```timedatectl status``` - посмотреть результат.
    <img src="img/1.png">