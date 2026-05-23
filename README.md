# KŪKAN ROBOTICS — デプロイ・運用ガイド

## ファイル構成

```
robotshop/
├── index.html     ← フロントエンド（お客様向けショッピングサイト）
├── admin.html     ← バックエンド管理画面（あなた専用）
└── README.md      ← このファイル
```

---

## 🚀 Vercel で無料公開する手順（10分）

### ステップ 1: GitHubアカウント作成
https://github.com を開き、無料アカウントを作成

### ステップ 2: リポジトリ作成
1. GitHub → 「New repository」をクリック
2. 名前: `kukanrobotics`
3. Public を選択
4. 「Create repository」

### ステップ 3: ファイルをアップロード
1. 「uploading an existing file」をクリック
2. `index.html` と `admin.html` を両方ドラッグ&ドロップ
3. 「Commit changes」

### ステップ 4: Vercel でデプロイ
1. https://vercel.com を開く
2. 「Sign Up」→「Continue with GitHub」
3. 「Add New Project」
4. `kukanrobotics` を選択 → 「Deploy」
5. 数十秒でデプロイ完了！

### 公開URL例
- **ショップ**: `https://kukanrobotics.vercel.app`
- **管理画面**: `https://kukanrobotics.vercel.app/admin.html`

### カスタムドメインの設定（オプション）
1. `kukanrobotics.jp` などを取得（お名前.comで年約1,500円）
2. Vercel → Project → Settings → Domains でドメインを追加

---

## 🔐 管理画面ログイン情報

| 項目 | 初期値 |
|------|-------|
| URL | `/admin.html` |
| ユーザー名 | `admin` |
| パスワード | `kukan2024` |

**⚠ 必ず最初にパスワードを変更してください**
管理画面 → 設定 → パスワード変更

---

## 💳 Stripe 決済の導入方法

1. https://stripe.com/jp でアカウント作成（無料）
2. ダッシュボード → 開発者 → API キーを取得
3. 管理画面 → 設定 → Stripe設定 にキーを入力
4. 決済手数料: **3.6%**（Stripe Japanの場合）

---

## 📦 注文が入ったときの流れ

```
1. 管理画面で注文確認（新規バッジが表示される）
   ↓
2. 顧客に送料・関税見積もりをメール送付
   ↓
3. 顧客から銀行振込 or PayPay で入金確認
   ↓
4. 管理画面 → 仕入れ・発注 で仕入れ先リンクを開く
   「発注完了」ボタンを押す
   ↓
5. 商品到着後、通関手続き（別途通関業者に依頼）
   ↓
6. 顧客に発送。ステータスを「発送中」→「完了」に更新
```

---

## 🔗 主要な仕入れ先

| 商品 | 仕入れ先 |
|------|---------|
| Unitree B2/Go2/H1 | https://www.unitree.com |
| DJI Agras T50 | https://ag.dji.com |
| DJI Matrice 350 | https://store.dji.com/jp |
| EHang EH216-S | https://www.ehang.com |
| DEEP Robotics Lynx | https://www.deeprobotics.cn |
| Fourier GR-1 | https://www.fourierintelligence.com |
| UBTECH Walker X | https://www.ubtrobot.com |

**Alibaba.com での仕入れ交渉ポイント：**
- 複数社から見積もりを取る
- 最小注文数（MOQ）を確認
- サンプル購入を先に検討
- エスクローでの支払いを推奨

---

## ⚠ 法的注意事項

### 日本での販売に必要な確認事項
- **電波法**: WiFi/Bluetooth搭載機器は技適マークが必要な場合あり
- **航空法**: ドローンは200g以上で機体登録・操縦ライセスが必要
- **特定商取引法**: 特定商取引法に基づく表記ページを追加推奨
- **関税**: 機械類は一般的に0〜5%（品目による）

### 推奨対応
- 通関業者との契約（例: 日通、ヤマト国際物流）
- 販売前に行政書士や弁護士に確認を推奨

---

## 📊 価格設定の考え方

```
仕入れ価格 × 150% = 販売価格（商品代金のみ）
+ 送料（実費・顧客負担）
+ 関税（商品価格の数%〜20%・顧客負担）
+ 通関費用（1万〜3万円程度・顧客負担）
```

---

## 🛠 よくある質問

**Q: 在庫は持つ必要があるか？**
A: 受注発注方式のため、在庫ゼロで始められます。注文が入ってから仕入れます。

**Q: 配送期間は？**
A: 中国から日本まで通常2〜4週間。EMS/DHLなら1〜2週間。

**Q: 商品が届かない場合は？**
A: Alibabaなどのプラットフォームのバイヤー保護を活用。大口はエスクローを使用。

---

*KŪKAN ROBOTICS 管理システム v1.0*
