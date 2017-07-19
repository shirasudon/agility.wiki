# サーバー➔クライアント

- ユーザー接続時

```
action: "USER_CONNECT"
```
- ユーザー切断時

```
action: "USER_DISCONNECT"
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
```

- 入力終了時

```
action: "TYPE_END"
```

- メッセージ受信時

```
action: "MESSAGE_RECEIVE"
room_id: 
sender_id: 
```