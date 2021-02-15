作成デイレクリに移動

pipenv install requests

Pipfile(生成)→Pipfile(必要パッケージ記入)

docker build -t [image_name] ./

docker run -d --name [container_name] -v "$(pwd)":/workspace [image_name] tail -f /dev/null

(tail -f /dev/null)はコンテナの自動ストップを阻止