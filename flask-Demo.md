# 编写一个简单的服务
    from flask import Flask
    app = Flask(__name__)

    @app.route("/")
    def hello():
        return "Hello World!"

# Service启动
    gunicorn -w 3 -b 127.0.0.1:8023 app:app