# AI Universe · Windows 用 AI デスクトップアプリ

AI Universe は **Codex**、**Claude Code**、**OpenCode** をひとつの画面で使える Windows 用 AI アプリです。PC に保存したチャットを再開し、コーディングエージェントにプロジェクトの調査を依頼して、ファイルごとに変更を確認できます。Rust 製の画面でローカルモデルとのチャットも利用できます。

<div align="center">
  <img src="v2/universo.png" alt="AI Universe" width="100%">
</div>

<p align="center">
  <strong>🌐 AI Universe は 5 言語に対応</strong><br>
  <a href="../README.md"><strong>🇧🇷&nbsp;Português</strong></a> &nbsp;
  <a href="english.md"><strong>🇺🇸&nbsp;English</strong></a> &nbsp;
  <a href="es.md"><strong>🇪🇸&nbsp;Español</strong></a> &nbsp;
  <kbd>🇯🇵&nbsp;日本語</kbd> &nbsp;
  <a href="zh.md"><strong>🇨🇳&nbsp;简体中文</strong></a>
</p>

<div align="center">
  <p>
    <a href="https://github.com/Dounty67/AI-Universe/releases/tag/v2.0.3"><img src="https://img.shields.io/github/v/release/Dounty67/AI-Universe?style=for-the-badge&amp;label=%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3&amp;labelColor=2c213c&amp;color=d1a6ff" height="28" alt="バージョン 2.0.3"></a>
    <a href="atualizacao-ja.md"><img src="https://img.shields.io/badge/UI-100%25%20Rust-ff91ba?style=for-the-badge&amp;logo=rust&amp;logoColor=ffffff&amp;labelColor=2c213c" height="28" alt="UI 100% Rust"></a>
    <a href="https://github.com/Dounty67/AI-Universe/releases"><img src="https://img.shields.io/github/downloads/Dounty67/AI-Universe/total?style=for-the-badge&amp;logo=github&amp;logoColor=ffffff&amp;labelColor=2c213c&amp;color=ffae66&amp;label=%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89&amp;cacheSeconds=300" height="28" alt="全バージョンのファイルの合計ダウンロード数"></a>
  </p>
  <p>
    <a href="https://github.com/Dounty67/AI-Universe/releases/download/v2.0.3/AI-Universe-Setup-2.0.3.exe"><img src="v2/instalar-ja.svg" height="46" alt="インストーラー"></a>
    &nbsp;
    <a href="https://github.com/Dounty67/AI-Universe/releases/download/v2.0.3/AI-Universe-2.0.3.exe"><img src="v2/avulso-ja.svg" height="46" alt="単体版 EXE"></a>
    <br>
    <sub>Windows x64 &nbsp; · &nbsp; 個人利用・組織内利用は無料</sub>
  </p>
</div>

<p align="center">
  <a href="guia-ja.md"><strong>使い方</strong></a> &nbsp; · &nbsp;
  <a href="atualizacao-ja.md"><strong>インストールと更新</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/Dounty67/AI-Universe/releases/tag/v2.0.3"><strong>リリースノート</strong></a>
</p>

## ✨ バージョン 2.0.3 の新機能

- 対応モデルでは推論メニューから **Fast** を選べます。Codex のモデルが同じなら、推論レベルを変えてもアクセス設定は変わりません。
- Codex と OpenCode ではテキストファイルを **1 件あたり 32 MiB** まで添付できます。
- AI が確認した写真や動画のサムネイルをクリックして拡大できます。
- **自動圧縮**で送信するテキストがどれだけ減ったか確認できます。元のチャット履歴はすべて残ります。

## 🧭 AI Universe のその他の機能

| 🧑‍🤝‍🧑 チャットごとのサブエージェント | 🔑 サービスごとのアカウント管理 |
| :--- | :--- |
| **Codex** の元のセッションでもコピーでも、人物アイコンから上限を設定できます。「5 つのサブエージェントでこれらのモジュールをレビューし、結果をまとめて」と頼んでみてください。 | **アカウントとログイン**で、未導入のクライアントを WinGet でインストールし、アカウントを追加して Codex、Claude Code、OpenCode で使用するものを選べます。 |

上限は Codex が同時に使用できるサブエージェント数です。実際の数はタスク、クライアント、サービスにより異なります。各サブエージェントが追加の利用枠を消費する場合があります。

## 💬 チャットの同期とローカルモデル

**🔄 Codex と Claude Code との自動同期**<br>
`Ctrl+U` を押すと、この PC に保存されている **Codex 経由の ChatGPT** と **Claude Code** のチャットを検索できます。新しいメッセージは「**同期済み**」に表示されるので、履歴をインポートし直す必要はありません。

**🦊 チャットを再開する 2 つの方法**<br>
元のセッションで返信するか、直近のやり取りを含むコピーを作成できます。コピーでは、**OpenCode** 経由で別のプロバイダーを試したり、**ローカルモデル**を選んだりできます。元のチャットはそのまま残ります。

**⚡ インターフェースとインストーラーをすべて Rust で実装**<br>
AI Universe の起動には Python、Node.js、Electron のインストールは不要です。外部エージェントには各サービスのクライアントを使用します。

**🌐 5 言語に対応**<br>
AI Universe は Windows の表示言語に合わせて起動します。「**[設定 → 一般 → 言語](guia-ja.md#言語を選ぶ)**」で **Português (Brasil)**、**English**、**Español**、**日本語**、**简体中文** から選べます。

> [!IMPORTANT]
> **バージョン 1.x をお使いの方へ**　Rust 版は別のプロファイルで起動します。以前のチャットは PC に残りますが、自動では移行されません。[更新前にバックアップするデータを確認する](atualizacao-ja.md#旧版からの移行)

[![AI Universe の操作例。チャットからファイルのレビュー、Workshop、テーマの選択まで](v2/demonstracao.gif)](guia-ja.md)

<p align="center"><sub>サンプルプロジェクト Atlas で依頼からレビューまでの流れを紹介します。デモをクリックするとガイドが開きます。</sub></p>

## 🔎 AI Universe の主な機能

| 💬 **チャットとサブエージェント** | 🧑‍💻 **ファイルごとのレビュー** |
| :--- | :--- |
| [![プロジェクトのチャットとサブエージェント](v2/conversa.png)](v2/conversa.png) | [![変更された行の比較](v2/revisao.png)](v2/revisao.png) |
| `Ctrl+L` で「**概要**」を開くと、このチャットで作業中のエージェントを確認できます。エージェントをクリックすると結果が表示されます。 | 追加された行と削除された行を比較できます。次の作業に進む前に、ファイルを選んで変更内容を確認しましょう。 |
| **🧩 スキルの Workshop** | **🌗 デザイン** |
| [![スキルライブラリ](v2/skills.png)](v2/skills.png) | [![インターフェースの配色と表示設定](v2/aparencia.png)](v2/aparencia.png) |
| 一度インストールすれば、対応するどのチャットでも使えます。`/` を入力してスキルを呼び出します。無効にするには「**有効**」の一覧を開きます。 | テーマを選び、配色、文字サイズ、画面のアニメーションを調整できます。 |

<p align="center"><sub>ポルトガル語の画面でサンプルデータを表示しています。画像をクリックすると拡大できます。</sub></p>

## 🚀 自分のプロジェクトで試す

1. `Ctrl+M` で**エージェントを選びます**。フォルダーの中を調べるには、プロジェクト用に設定した **OpenCode** など、ファイルを読み取れるエージェントを使います。
2. `Ctrl+O` で**フォルダーを開き**、`Ctrl+N` で新しいチャットを作成します。プロジェクトを読み解く手がかりをエージェントに聞いてみましょう。

   > このプロジェクトはどこから読めばいいですか？ 重要なファイルを挙げて、簡単なテストを 1 つ提案してください。ファイルは変更しないでください。

3. 「**概要**」で**参照元を確認します**。説明に出てきたファイルを開き、内容を照らし合わせてみましょう。編集を許可する前に、[各アクセス権でできることを確認してください](guia-ja.md#データとアクセス権)。

**テキストで試してみたい場合**は、「**設定 → ローカル AI**」でモデルをダウンロードし、チャットに文章を貼り付けます。内蔵モデルはダウンロード後にオフラインでも使えます。入力はテキストのみです。

## 💡 よくある質問

<details>
<summary><strong>「同期済み」にはどのチャットが表示されますか？</strong></summary>

初期設定では自動検索が有効で、Codex と Claude Code のローカル履歴を読み込みます。ChatGPT や Claude のウェブサイトにしかないチャットは一覧に表示されません。元のセッションで返信するには、それぞれのクライアントでアカウントにログインしてください。[送信先の選び方を見る](guia-ja.md#チャットを再開する)

</details>

<details>
<summary><strong>AI が作業している間もメッセージを書けますか？</strong></summary>

はい。「**設定 → 一般 → AI の回答中に送信する場合**」で、次のメッセージを送信待ちにするか、実行中のタスクの方向を変えるかを選べます。送信待ちの依頼は編集や削除ができます。Persistent モードではすぐにタスクの方向を変えます。[送信待ちの仕組みを見る](guia-ja.md#コンテキストと送信待ちの管理)

</details>

<details>
<summary><strong>料金はかかりますか？ 利用枠はどこで確認できますか？</strong></summary>

個人利用や組織内での利用は無料です。AI プロバイダーによっては利用料金やサブスクリプションが必要です。「**プロフィールと使用量**」でアカウントとワークスペースを選ぶと、サービスから提供された利用上限やリセット日を確認できます。対応するローカルモデルも利用できます。

</details>

<details>
<summary><strong>どのファイルをダウンロードすればいいですか？ 新機能はどこで確認できますか？</strong></summary>

ショートカットを作成する場合はインストーラーを使います。単体の EXE ファイルを直接開くこともできます。どちらも Windows x64 用です。内蔵ブラウザーは必要に応じて WebView2 を使用します。

「**アカウントとログイン**」の横にある**星形のアイコン**をクリックすると、新機能を確認できます。自動チェックを有効にすると、Rust 版では新しいバージョンがある場合に限り、24 時間に最大 1 回通知が表示されます。[インストールと更新の手順を見る](atualizacao-ja.md)

[![インストーラーのプレビュー](v2/instalador.png)](atualizacao-ja.md)

</details>

---

<div align="center">
  <img src="v2/icone.png" width="54" alt="">
  <p><a href="https://github.com/Dounty67/AI-Universe/issues"><strong>問題を報告する</strong></a> &nbsp; · &nbsp; <a href="https://github.com/Dounty67/AI-Universe/releases/download/v2.0.3/SHA256SUMS.txt">ダウンロードの検証</a> &nbsp; · &nbsp; <a href="../LICENSE">ライセンス</a> &nbsp; · &nbsp; <a href="AVISOS.txt">第三者に関する通知</a></p>
  <sub>© 2026 Dounty67. All rights reserved.</sub>
</div>
