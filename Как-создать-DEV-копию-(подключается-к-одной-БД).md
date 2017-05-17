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
Либо можно [настроить через ssh-ключи](https://github.com/kulichkov-roman/YourTools/wiki/%D0%9A%D0%B0%D0%BA-%D0%B4%D0%BE%D0%B1%D0%B0%D0%B2%D0%B8%D1%82%D1%8C-%D1%83%D0%B4%D0%B0%D0%BB%D0%B5%D0%BD%D0%BD%D1%8B%D0%B9-%D1%80%D0%B5%D0%BF%D0%BE%D0%B7%D0%B8%D1%82%D0%BE%D1%80%D0%B8%D0%B9-(ssh))

+ На dev-сервере в пустой папке проекта 
    git clone https://github.com/kulichkov-roman/ropt.git .

+ Разворачиваем в этой же папке резервную копию с основного сайта

+ Копируем файлы на остальные dev-копии
[ТОЧКА ВАЖНА - без нее не скопируются файлы и папки, начинающиеся с .]
cp -r ~/ropt-a.kulichkov.pro/. ~/ropt-b.kulichkov.pro/