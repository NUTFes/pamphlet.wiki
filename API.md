# ヘルスチェック

- `GET      /healthz`

# ユーザー関連
ユーザー全体

- `GET      /user`

ユーザーIDで取得

- `GET      /user/:id`

# ログインが必要なもの
ログイン

- `POST     /auth`
```
id :  user_id
password :  パスワード
```

シフトの出席
- `POST     /auth/attendance`
```
id :  shift_id
```

# シフト取得関連
ユーザーのシフト

- `GET      /shift/:user_id`

- `GET      /shift/:user_id/:date`

- `GET      /shift/:user_id/:date/:weather`