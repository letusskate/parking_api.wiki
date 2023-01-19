# 项目的正确部署方式
* 打开git bash
* git clone https://github.com/letusskate/parking_api.git
* pycharm open 这个文件夹
* 新建pycharm虚拟环境，base环境选择python3.9、pyhon3.8或者python3.7
* 在pycham下方选项卡打开venv
* pip install -r requirements.txt -i https://pypi.douban.com/simple
* python manage.py makemigrations
* python manage.py migrate
* python manage.py runserver 项目启动成功
* 调用接口的方法，参考doc文件夹里面的文档