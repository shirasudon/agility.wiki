# サーバー➔クライアント

- ユーザー接続時

```
action: "USER_CONNECT"
user_id:
```
- ユーザー切断時

```
action: "USER_DISCONNECT"
user_id
```

- ルーム作成時

```
action: "CREATE_ROOM"
room_id: 
```

# 共通

- 既読時

```
action: "READ"
```

- 入力開始時

```
action: "TYPE_START"
room_id:
sender_id:
```

- 入力終了時

```
action: "TYPE_END"
room_id: 
sender_id: 
```

- メッセージ送受信

```
action: "CHAT_MESSAGE"
room_id: 
sender_id: 
content: 
```

# クライアント→サーバー

- ルーム入室

```
action: "ENTER_ROOM"
room_id: 
sender_id:
```

- ルーム退出

```
action: "EXIT_ROOM"
room_id: 
sender_id:
```