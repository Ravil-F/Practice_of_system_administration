# Настройка сети ОС.

1. Зададим название машины вида user-1.
    Для измения имени хоста в современных версиях Debian (systemd) используется команда hostnamectl:
     * ```sudo hostnamectl set-hostname <hostname>```
     * ```hostnamectl status | grep "Static hostname"``` - убедимся, что имя применилось.
     <img src="img/0.png">