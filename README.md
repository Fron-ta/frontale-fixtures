# frontale-fixtures

川崎フロンターレの試合日程データを JSON 形式で管理・配信するリポジトリです。

## ファイル構成

- `fixtures.json` — 試合日程データ本体
- `README.md` — 本ドキュメント

## データ形式 (`fixtures.json`)

### ルートオブジェクト

| フィールド | 型 | 説明 | 例 |
| --- | --- | --- | --- |
| `fixtures` | `Fixture[]` | 試合日程の配列（日付順） | `[...]` |
| `updated` | `string` | データ最終更新日（`YYYY-MM-DD`） | `"2026-12-11"` |

### `Fixture` オブジェクト

| フィールド | 型 | 説明 | 例 |
| --- | --- | --- | --- |
| `competition` | `string` | 大会名 | `"J1"`, `"天皇杯"` |
| `date` | `string` | 試合開催日（`YYYY-MM-DD`） | `"2026-11-29"` |
| `home` | `boolean` | ホーム開催なら `true`、アウェイなら `false` | `true` |
| `kickoff` | `string \| null` | キックオフ時刻（`HH:MM`、JST）。未定の場合は `null` | `"15:00"`, `null` |
| `opponent` | `string` | 対戦相手の略称 | `"G大阪"` |
| `opponentFull` | `string` | 対戦相手の正式名称 | `"ガンバ大阪"` |
| `section` | `number \| null` | リーグ戦の節番号。カップ戦など節がない場合は `null` | `17`, `null` |
| `round` | `string \| null` | トーナメント戦のラウンド名。リーグ戦の場合は `null` | `"ラウンド16"`, `null` |

### データ例

```json
{
  "fixtures": [
    {
      "competition": "J1",
      "date": "2026-11-29",
      "home": true,
      "kickoff": "15:00",
      "opponent": "G大阪",
      "opponentFull": "ガンバ大阪",
      "section": 17,
      "round": null
    },
    {
      "competition": "天皇杯",
      "date": "2026-12-09",
      "home": true,
      "kickoff": "19:00",
      "opponent": "横浜FM",
      "opponentFull": "横浜F・マリノス",
      "section": null,
      "round": "ラウンド16"
    },
    {
      "competition": "J1",
      "date": "2027-03-13",
      "home": false,
      "kickoff": null,
      "opponent": "京都",
      "opponentFull": "京都サンガF.C.",
      "section": 26,
      "round": null
    }
  ],
  "updated": "2026-12-11"
}
```

## 取得例

GitHub の Raw URL から直接 JSON を取得できます。

```bash
curl -s https://raw.githubusercontent.com/Fron-ta/frontale-fixtures/main/fixtures.json | jq .
```

```javascript
const res = await fetch(
  "https://raw.githubusercontent.com/Fron-ta/frontale-fixtures/main/fixtures.json"
);
const data = await res.json();
console.log(data.updated, data.fixtures.length);
```

## データ更新時のルール

- 試合日程を追加・変更した場合は、ルート直下の `updated` を更新日（`YYYY-MM-DD`）に変更してください。
- キックオフ時刻が未確定の試合は `kickoff` を `null` に設定してください。
- リーグ戦では `section` に数値を設定し `round` を `null`、カップ戦・トーナメント戦では `round` に文字列を設定し `section` を `null` にしてください。
