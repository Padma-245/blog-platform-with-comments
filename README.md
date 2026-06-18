from flask import Flask, request, redirect, session, render_template_string
import sqlite3

app = Flask(__name__)
app.secret_key = "blog123"

conn = sqlite3.connect("blog.db", check_same_thread=False)
cur = conn.cursor()

# Users Table
cur.execute("""
CREATE TABLE IF NOT EXISTS users(
id INTEGER PRIMARY KEY AUTOINCREMENT,
username TEXT,
password TEXT
)
""")

# Posts Table
cur.execute("""
CREATE TABLE IF NOT EXISTS posts(
id INTEGER PRIMARY KEY AUTOINCREMENT,
title TEXT,
content TEXT,
author TEXT
)
""")

# Comments Table
cur.execute("""
CREATE TABLE IF NOT EXISTS comments(
id INTEGER PRIMARY KEY AUTOINCREMENT,
post_id INTEGER,
username TEXT,
comment TEXT
)
""")

conn.commit()

HTML = """

<html>

<head>

<title>Blog Platform</title>

<style>

body{
font-family:Arial;
padding:20px;
}

.card{
border:1px solid #ccc;
padding:15px;
margin:10px;
border-radius:10px;
}

input,textarea{
width:100%;
padding:10px;
margin:5px;
}

button{
padding:8px;
}

</style>

</head>

<body>

%s

</body>

</html>

"""


@app.route("/", methods=["GET","POST"])
def register():

    if request.method=="POST":

        user=request.form["user"]
        password=request.form["pass"]

        cur.execute(
            "INSERT INTO users(username,password) VALUES(?,?)",
            (user,password)
        )

        conn.commit()

        return redirect("/login")

    return render_template_string(
        HTML %
"""
<h2>Register</h2>

<form method=post>

<input name=user placeholder=Username>

<input name=pass type=password placeholder=Password>

<button>Create Account</button>

</form>

<a href=/login>Login</a>
"""
    )


@app.route("/login", methods=["GET","POST"])
def login():

    if request.method=="POST":

        u=request.form["user"]
        p=request.form["pass"]

        cur.execute(
            "SELECT * FROM users WHERE username=? AND password=?",
            (u,p)
        )

        if cur.fetchone():

            session["user"]=u

            return redirect("/dashboard")

    return render_template_string(
        HTML %
"""
<h2>Login</h2>

<form method=post>

<input name=user>

<input name=pass type=password>

<button>Login</button>

</form>
"""
    )


@app.route("/dashboard", methods=["GET","POST"])
def dashboard():

    if "user" not in session:
        return redirect("/login")

    if request.method=="POST":

        title=request.form["title"]
        content=request.form["content"]

        cur.execute(
            """
            INSERT INTO posts
            (title,content,author)
            VALUES(?,?,?)
            """,
            (
                title,
                content,
                session["user"]
            )
        )

        conn.commit()

    cur.execute("SELECT * FROM posts")

    rows=cur.fetchall()

    posts=""

    for p in rows:

        posts+=f"""

<div class=card>

<h3>{p[1]}</h3>

<p>{p[2]}</p>

<p>Author: {p[3]}</p>

<a href=/comment/{p[0]}>
Comments
</a>

<a href=/delete/{p[0]}>
Delete
</a>

</div>

"""

    return render_template_string(
        HTML %
f"""

<h2>Welcome {session['user']}</h2>

<form method=post>

<input name=title placeholder=Title>

<textarea name=content></textarea>

<button>Create Post</button>

</form>

{posts}

"""
    )


@app.route("/comment/<int:id>", methods=["GET","POST"])
def comment(id):

    if request.method=="POST":

        text=request.form["comment"]

        cur.execute(
            """
            INSERT INTO comments
            (post_id,username,comment)
            VALUES(?,?,?)
            """,
            (
                id,
                session["user"],
                text
            )
        )

        conn.commit()

    cur.execute(
        "SELECT * FROM comments WHERE post_id=?",
        (id,)
    )

    rows=cur.fetchall()

    output=""

    for c in rows:

        output+=f"""

<div class=card>

{c[2]}

:

{c[3]}

</div>

"""

    return render_template_string(
        HTML %
f"""

<form method=post>

<input name=comment>

<button>Add Comment</button>

</form>

{output}

"""
    )


@app.route("/delete/<int:id>")
def delete(id):

    cur.execute(
        "DELETE FROM posts WHERE id=?",
        (id,)
    )

    conn.commit()

    return redirect("/dashboard")


if __name__=="__main__":

    app.run(debug=True)
