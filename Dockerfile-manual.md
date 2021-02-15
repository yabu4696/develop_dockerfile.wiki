* 作成デイレクリに移動

* $ git clone https://github.com/yabu4696/develop_dockerfile/dockerfile

* $ mv develop_dockerfile/dockerfile ./

* $ rm -rf develop_dockerfile/

* $ pipenv install

* $ Pipfile(生成)→Pipfile(必要パッケージ記入)

* $ pipenv install(Pipfile.lockにパッケージのバージョンを保存)

* $ docker build -t [image_name] ./

* $ docker run -d --name [container_name] -v "$(pwd)":/workspace [image_name] tail -f /dev/null
> (tail -f /dev/null)はコンテナの自動ストップを阻止

* $ docker container exec -it [container_name] bash