CL : クライアント
SV : サーバ

## Ping
PingPong(CL->SV, CL<-SV)
```
new RPC.Ping(new RPC.PingPayload(text)) // string text
```

## Login
ログイン(CL->SV)
```
new RPC.Login(new RPC.LoginPayload(playerName) // string playerName
```

## LoginResponse
ログインレスポンス(SV->CL)
```
new RPC.LoginResponse(new RPC.LoginResponsePayload(userId) // int userId
```

## PlayerUpdate
自プレイヤー位置送信(CL->SV)
```
new RPC.PlayerUpdate(new RPC.PlayerUpdatePayload(userId, position)) // int userId, Position position
```

## Sync
全プレイヤー位置通知(SV->CL)
```
new RPC.Sync(new RPC.SyncPayload(players)) // List<Player> players
```
