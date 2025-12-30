import os
import sqlite3
from flask import Flask, render_template, request, redirect, url_for, flash, g
from flask_login import LoginManager, UserMixin, login_user, login_required, logout_user, current_user
from werkzeug.security import generate_password_hash, check_password_hash

app = Flask(__name__)
app.config['SECRET_KEY'] = os.environ.get('SECRET_KEY', 'dev_key_for_testing_only')
app.config['DATABASE'] = 'edu_online.db'

login_manager = LoginManager()
login_manager.init_app(app)
login_manager.login_view = 'login'

# --- 数据库操作 ---
def get_db():
    if 'db' not in g:
        g.db = sqlite3.connect(app.config['DATABASE'])
        g.db.row_factory = sqlite3.Row
    return g.db

@app.teardown_appcontext
def close_db(e=None):
    db = g.pop('db', None)
    if db is not None:
        db.close()

def init_db():
    with app.app_context():
        db = get_db()
        with app.open_resource('schema.sql', mode='r') as f:
            db.executescript(f.read())
        # 插入一些测试课程数据
        db.execute(
            'INSERT INTO courses (title, description, instructor, duration) VALUES (?, ?, ?, ?)',
            ('Python 编程入门', '从零开始学习Python基础语法和编程思想。', '张教授', '8周')
        )
        db.execute(
            'INSERT INTO courses (title, description, instructor, duration) VALUES (?, ?, ?, ?)',
            ('Web开发实战', '学习HTML, CSS, JavaScript和Flask框架，开发一个完整网站。', '李老师', '12周')
        )
        db.commit()
        print('数据库初始化成功，并插入了测试数据。')

# --- 用户模型 ---
class User(UserMixin):
    def __init__(self, id, username, email, password_hash):
        self.id = id
        self.username = username
        self.email = email
        self.password_hash = password_hash

@login_manager.user_loader
def load_user(user_id):
    db = get_db()
    user = db.execute('SELECT * FROM users WHERE id = ?', (user_id,)).fetchone()
    if user is None:
        return None
    return User(user['id'], user['username'], user['email'], user['password_hash'])

# --- 路由 ---
@app.route('/')
def index():
    db = get_db()
    courses = db.execute('SELECT * FROM courses').fetchall()
    return render_template('index.html', courses=courses)

@app.route('/register', methods=['GET', 'POST'])
def register():
    if request.method == 'POST':
        username = request.form['username']
        email = request.form['email']
        password = request.form['password']

        db = get_db()
        error = None

        if not username:
            error = '用户名不能为空。'
        elif not email:
            error = '邮箱不能为空。'
        elif not password:
            error = '密码不能为空。'
        elif db.execute('SELECT id FROM users WHERE username = ?', (username,)).fetchone() is not None:
            error = f'用户名 {username} 已被注册。'
        elif db.execute('SELECT id FROM users WHERE email = ?', (email,)).fetchone() is not None:
            error = f'邮箱 {email} 已被注册。'

        if error is None:
            db.execute(
                'INSERT INTO users (username, email, password_hash) VALUES (?, ?, ?)',
                (username, email, generate_password_hash(password))
            )
            db.commit()
            flash('注册成功，请登录！', 'success')
            return redirect(url_for('login'))

        flash(error, 'danger')

    return render_template('register.html')

@app.route('/login', methods=['GET', 'POST'])
def login():
    if request.method == 'POST':
        username = request.form['username']
        password = request.form['password']

        db = get_db()
        error = None
        user = db.execute('SELECT * FROM users WHERE username = ?', (username,)).fetchone()

        if user is None:
            error = '用户名不存在。'
        elif not check_password_hash(user['password_hash'], password):
            error = '密码错误。'

        if error is None:
            user_obj = User(user['id'], user['username'], user['email'], user['password_hash'])
            login_user(user_obj)
            flash('登录成功！', 'success')
            next_page = request.args.get('next')
            return redirect(next_page or url_for('index'))

        flash(error, 'danger')

    return render_template('login.html')

@app.route('/logout')
@login_required
def logout():
    logout_user()
    flash('已成功退出登录。', 'info')
    return redirect(url_for('index'))

@app.route('/course/<int:course_id>')
@login_required
def course(course_id):
    db = get_db()
    course = db.execute('SELECT * FROM courses WHERE id = ?', (course_id,)).fetchone()
    if course is None:
        flash('未找到该课程。', 'danger')
        return redirect(url_for('index'))
    return render_template('course.html', course=course)

if __name__ == '__main__':
    if not os.path.exists(app.config['DATABASE']):
        init_db()
    app.run(debug=True)
