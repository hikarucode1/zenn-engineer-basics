---
title: "バイト先の塾のシフト管理を Web アプリにして、本番で使ってもらうまで"
emoji: "🗓️"
type: "tech"
topics: ["nextjs", "supabase", "個人開発", "typescript", "webpush"]
published: false
---

## TL;DR

アルバイトをしている個別指導塾の校舎のために、講師のシフトを管理する Web アプリ **shift-manager** を作り、2026年11月から教室長と講師に実際に使ってもらっています。

- 講師は**スマホ**でシフトの確認・希望提出・欠勤申請、教室長は**PC**で座席表の取り込み・承認・代講の手配
- いちばん大事にしたのは「**今の仕事のやり方を変えない**」こと。教室長がもともと作っている Excel の座席表をそのまま取り込めるようにしました
- 技術は Next.js 16 / Supabase / Drizzle ORM / Web Push / Vercel

この記事では、作った理由と、実際の運用に乗せるために判断が要った 4 つの実装を紹介します。

コード: https://github.com/hikarucode1/shift-manager

![講師のホーム画面（スマホ）](/images/shift-manager/tutor-home.png =300x)
*講師のホーム画面。画像はすべて見本のデータです*

---

## なぜ作ったか

塾のシフトまわりは、Excel の座席表・LINE・紙の記入で回っていました。

- 講師はシフトの希望を毎回紙や LINE で出し、教室長がそれを Excel に打ち直す
- 欠勤や代講の連絡が LINE に流れて、誰が代わりに入るのか追いにくい
- 確定したシフトを講師が確認したかどうか、教室長からは分からない

講師として現場にいて、ここが一番手間がかかっていると感じていました。そこで「教室長と講師の両方の手間を減らす」ことを目標に作り始めました。

## できること

| 講師（スマホ） | 教室長（PC） |
| --- | --- |
| 今週・来週のシフトを見て「確認しました」を押す | Excel の座席表を取り込んでシフトを公開 |
| レギュラー・講習のシフト希望を出す | 希望をヒートマップや表で見て決める |
| 欠勤・休み希望を申請する | 欠勤を承認し、代講を指名・募集する |
| 代講の募集に応募する | 講師全員へお知らせを送る（既読も分かる） |
| 出勤前のリマインドをスマホ通知で受け取る | 月のスケジュールを PDF で出す |

![教室長のダッシュボード（PC）](/images/shift-manager/admin-dashboard.png)
*教室長のダッシュボード。今週の確定コマ・未承認の申請・希望の提出状況がひと目で分かる*

---

## 実装1: 座席表の Excel をそのまま取り込む

教室長は毎週、Excel で座席表（どのコマに、どの講師が、どの生徒を見るか）を作っています。ここに「アプリにも同じ内容を入力してください」とお願いすると、仕事が増えるだけで使ってもらえません。

そこで、**座席表の Excel をアップロードするだけで、その週のシフトが講師に公開される**ようにしました。流れはこうです。

1. Excel（.xlsx）を読み、これまで使っていた CSV と同じ形の文字列にする
2. CSV を解析し、座席表の講師名をアプリの講師アカウントに突き合わせる
3. 教室長が突き合わせを確認して「公開」を押すと、講師のホームに出る

最初は CSV（Shift_JIS）で受け取っていましたが、教室長は**体験授業の生徒を赤字にしている**ことが分かりました。CSV にすると色が消えるので、Excel のまま受け取り、赤字のセルに印を付けてから CSV の解析に流しています。

```ts:src/lib/shift-xlsx.ts
/** 体験授業の生徒の印。CSV で手で書いても同じ意味になる */
export const TRIAL_PREFIX = "【体験】";

/** 赤っぽい文字色か (FF0000 のほか、濃い赤 C00000 なども) */
export function isRedArgb(argb: string | undefined): boolean {
  if (!argb || !/^[0-9a-fA-F]{6,8}$/.test(argb)) return false;
  const hex = argb.length === 8 ? argb.slice(2) : argb;
  const r = parseInt(hex.slice(0, 2), 16);
  const g = parseInt(hex.slice(2, 4), 16);
  const b = parseInt(hex.slice(4, 6), 16);
  return r >= 0xc0 && g < 0x60 && b < 0x60;
}
```

Excel を CSV と同じ形に変換してから既存の解析に乗せることで、解析のロジックは 1 本のままにできました。

![取り込んだ週のシフト](/images/shift-manager/admin-weekly.png)
*取り込んだ週のシフト。上には講師が「確認しました」を押したかが出る*

## 実装2: 欠勤の承認と代講の手配を 1 回で

塾で一番バタバタするのは、講師が休むときの代講探しです。アプリでは、教室長が欠勤を承認するときに、代講を

- **指名する**（この人に頼む）
- **募集に出す**（出られる人に手を挙げてもらう）
- **何もしない**（あとで決める）

の 3 つから選べるようにしました。指名された講師にはスマホに通知が届き、受けるか断るかを返せます。断られたら、教室長のダッシュボードに「代講が決まっていない欠勤」として残ります。

![欠勤の承認と代講の手配](/images/shift-manager/admin-requests.png)

最初は「承認」と「代講探し」が別々の操作でしたが、本番環境で通しで試したときに手間が多いと分かり、承認と同時に選べる形にまとめました。

## 実装3: LINE の代わりの通知（Web Push ＋ pg_cron）

講師への連絡は LINE が中心だったので、アプリを開かなくても気づける必要がありました。そこで Web Push でスマホに通知を出しています（iPhone はホーム画面に追加すると通知を受け取れます）。

出勤前のリマインドや「提出締切は明日です」のように、**決まった時刻に送る通知**は、Supabase の `pg_cron` から 5 分ごとにアプリの API を呼び、その時点で送るべきものを送る形にしました。Vercel の Cron は無料プランだと 1 日 1 回までなので、細かい間隔で回せる pg_cron を使っています。

API はログインなしで呼ばれるので、合言葉（`CRON_SECRET`）が一致しなければ何もしません。未設定のときは常に 503 を返し、合言葉なしで開いたままにならないようにしています。

```ts:src/app/api/cron/shift-reminders/route.ts
function authorized(header: string | null, secret: string): boolean {
  const a = Buffer.from(header ?? "");
  const b = Buffer.from(`Bearer ${secret}`);
  return a.length === b.length && timingSafeEqual(a, b);
}

export async function POST(req: Request) {
  const secret = process.env.CRON_SECRET;
  if (!secret || secret.length < 16) {
    return Response.json({ ok: false, error: "not configured" }, { status: 503 });
  }
  if (!authorized(req.headers.get("authorization"), secret)) {
    return Response.json({ ok: false }, { status: 401 });
  }
  // 出勤前のリマインド・提出開始・締切前日の通知を送る
}
```

## 実装4: 本番のデータを守る

講師の名前やシフト、生徒の名前を扱うので、公開前に「データが漏れない・消えない」ことを確かめました。

### 公開キーではテーブルを読めないようにする

Supabase はブラウザに公開するキー（anon キー）で、テーブルを直接読める API（PostgREST）が用意されています。このアプリでは**データの読み書きをすべてサーバーを通す**ことにして、全テーブルで Row Level Security を有効にし、公開キーのロールからは権限を外しました。新しくテーブルを足したときに外し忘れないよう、マイグレーションを検査するスクリプトも CI で回しています。

### プレビュー環境が本番 DB につながっていた

Vercel では Pull Request ごとにプレビュー環境ができます。ところが Supabase 連携が入れた環境変数は Production と Preview の両方に付いたまま外せず、**まだマージしていない PR のプレビューが本番 DB を読み書きできる**状態になっていました。

Vercel 側では直せなかったので、コード側でプレビューのときは本番の接続先を使わないようにしました。

```ts:src/db/connection-url.ts
export const PREVIEW_BLOCKED_DATABASE_URL =
  "postgres://preview-db-disabled.invalid:5432/none";

export function resolveDatabaseUrl(env = process.env): string | undefined {
  if (env.VERCEL_ENV === "preview") {
    return env.PREVIEW_DATABASE_URL || PREVIEW_BLOCKED_DATABASE_URL;
  }
  return env.DATABASE_URL;
}
```

`.invalid` は名前解決できないことが決まっているドメインなので、ビルドは通しつつ、画面を開いたときだけ DB のエラーになります。

### 毎朝のバックアップ

本番 DB は GitHub Actions で毎朝 5 時にダンプを取り、暗号化して 90 日分残しています。戻し方の手順もリポジトリに書いておきました。

---

## 運用に乗せるまでにやったこと

作るより、**使ってもらえる状態にする**ほうが大変でした。

- **本番での動作テスト**: 54 項目の確認表を作り、本番環境で 1 つずつ確かめた
- **教室長レビュー**: 公開前に教室長に画面を触ってもらい、出てきた要望を 1 件ずつ Pull Request にして直した
- **使い方ページ**: 講師用・教室長用の操作説明をアプリの中に用意した。画像は見本のデータを入れた手元の DB から Playwright で撮っているので、画面を変えたら撮り直すだけで済む

![講習の希望のヒートマップ](/images/shift-manager/admin-training.png)
*講習の希望を、コマごとに出られる人数の濃さで見せる画面*

## 開発の進め方

開発は AI（Claude Code）と一緒に進めました。要望の整理・画面の決定・レビューは自分で行い、実装の多くを AI に任せています。変更はすべて Pull Request にし、型チェック・Lint・ビルドを CI で通してからマージしました（マージした PR は 230 件ほど）。

AI に任せる部分が大きいぶん、「何を作るか」「どこまで作らないか」を自分で決めることと、**本物の座席表を取り込むところから講師の画面まで通しで確かめる**ことを大事にしました。画面だけ確かめて取り込みの不具合を見落とし、本番で動いていなかったことがあったからです。

## 技術スタック

| | |
| --- | --- |
| 画面・サーバー | Next.js 16（App Router）, TypeScript, React 19 |
| デザイン | Tailwind CSS v4, shadcn/ui |
| データベース・ログイン | Supabase（PostgreSQL, Auth）, Drizzle ORM |
| 通知 | Web Push, pg_cron |
| ホスティング | Vercel（東京リージョン）, GitHub Actions |
| テスト | Vitest, Playwright（画面の撮影） |

## まとめ

- 現場の仕事のやり方（Excel の座席表）を変えずに、その上にアプリを載せた
- 一番手間のかかる「欠勤と代講」を、承認と同時に手配できるようにした
- LINE の代わりに Web Push と pg_cron で通知を届けた
- 本番データは RLS・プレビューの切り離し・毎朝のバックアップで守った

自分がバイトをしている現場の困りごとから作ったので、教室長や講師の反応を直接聞けるのが一番の楽しさでした。これからも運用しながら直していきます。
