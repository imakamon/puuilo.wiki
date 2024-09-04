## ПК для прошивки маршрутизатора
Для прошивки маршрутизатора нам потребуется ПК с Linux (пример приведён для Ubuntu Desktop, но это не принципиально). 
Если есть только ПК с Windows:
* Устанавливаем среду виртуализации
* Создаём виртуальную машину
* Устанавливаем на неё Ubuntu Desktop

Когда ПК с Linux готов:
* Запускаем терминал, на все вопросы жмём Yes
```
sudo apt update 
sudo apt upgrade
sudo apt install git python3-pip python3
```
* Клонируем репозиторий **acecilia/OpenWRTInvasion** и ставим зависимости.
```
git clone https://github.com/acecilia/OpenWRTInvasion.git
cd OpenWRTInvasion
pip3 install -r requirements.txt
```