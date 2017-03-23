+ На боевом создаем резервную копию сайта

+ Создаем (!) пустой (!) репозиторий на GitHub-е или BitBucket-е
понадобится ссылка на него
[https://github.com/kulichkov-roman/ropt.git]

+ На боевом сервере добавляем .gitignore
https://github.com/kulichkov-roman/ropt/blob/master/.gitignore

+ На боевом выполняем команды
````````
git init
git add .
git commit -m "initial commit"
[путь заменить на нужный]git remote add origin https://github.com/kulichkov-roman/ropt.git
git push -u origin master
````````
Либо можно настроить через ssh-ключи http://stackoverflow.com/questions/2643502/git-permission-denied-publickey

+ На dev-сервере в пустой папке проекта 
    git clone https://github.com/kulichkov-roman/ropt.git .

+ Разворачиваем в этой же папке резервную копию с основного сайта

+ Копируем файлы на остальные dev-копии
[ТОЧКА ВАЖНА - без нее не скопируются файлы и папки, начинающиеся с .]
cp -r ~/ropt-a.kulichkov.pro/. ~/ropt-b.kulichkov.pro/