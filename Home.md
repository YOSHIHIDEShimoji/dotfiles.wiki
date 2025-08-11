<html><head></head><body><h1>dotfiles-mac Wiki</h1>
<p>このWikiでは、dotfiles-macリポジトリの詳細な設定内容と使用方法を解説します。</p>
<h2>📚 ドキュメント一覧</h2>
<h3>セットアップガイド</h3>
<ul>
<li><a href="https://claude.ai/chat/6ef295b3-076d-4f41-b515-50a092b60a68#detailed-setup-guide">詳細セットアップガイド</a> - 手動セットアップと詳細設定</li>
<li><a href="https://claude.ai/chat/6ef295b3-076d-4f41-b515-50a092b60a68#troubleshooting">トラブルシューティング</a> - よくある問題と解決方法</li>
</ul>
<h3>設定リファレンス</h3>
<ul>
<li><a href="https://claude.ai/chat/6ef295b3-076d-4f41-b515-50a092b60a68#karabiner-configuration">Karabiner-Elements設定詳解</a> - キーバインドのカスタマイズ方法</li>
<li><a href="https://claude.ai/chat/6ef295b3-076d-4f41-b515-50a092b60a68#zsh-functions-reference">Zsh関数リファレンス</a> - 全関数の詳細説明</li>
<li><a href="https://claude.ai/chat/6ef295b3-076d-4f41-b515-50a092b60a68#aliases-reference">エイリアス一覧</a> - 利用可能なエイリアス</li>
</ul>
<h3>カスタマイズ</h3>
<ul>
<li><a href="https://claude.ai/chat/6ef295b3-076d-4f41-b515-50a092b60a68#tips-and-tricks">Tips &amp; Tricks</a> - 生産性を上げる使い方</li>
<li><a href="https://claude.ai/chat/6ef295b3-076d-4f41-b515-50a092b60a68#advanced-customization">高度なカスタマイズ</a> - 独自の設定追加方法</li>
</ul>
<hr>
<h1>Detailed Setup Guide</h1>
<h2>完全な初期セットアップ手順</h2>
<p>新しいMacで最初から環境を構築する場合の完全な手順です。</p>
<h3>1. Xcode Command Line Tools のインストール</h3>
<pre><code class="language-bash"># Command Line Toolsをインストール（ダイアログが表示されます）
xcode-select --install
</code></pre>
<h3>2. Homebrew のインストール</h3>
<pre><code class="language-bash"># Homebrewインストールスクリプトを実行
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
</code></pre>
<h3>3. Git インストールとPATH設定</h3>
<pre><code class="language-bash"># Homebrewでgitをインストール
brew install git

# PATHを設定（M1/M2 Macの場合）
export PATH="/opt/homebrew/bin:/opt/homebrew/sbin:$PATH"

# Intel Macの場合は以下を使用
# export PATH="/usr/local/bin:/usr/local/sbin:$PATH"
</code></pre>
<h3>4. SSH鍵の生成とGitHub設定</h3>
<pre><code class="language-bash"># Ed25519 SSH鍵を生成（メールアドレスは自分のものに変更）
ssh-keygen -t ed25519 -C "g.y.shimoji@gmail.com"

# 公開鍵を表示（この内容をコピー）
cat ~/.ssh/id_ed25519.pub
</code></pre>
<h3>5. GitHubにSSH鍵を登録</h3>
<ol>
<li><a href="https://github.com/settings/keys">GitHub SSH Keys設定</a>にアクセス</li>
<li>"New SSH key"をクリック</li>
<li>タイトルを入力（例: "MacBook Pro 2024"）</li>
<li>上記でコピーした公開鍵を貼り付け</li>
<li>"Add SSH key"をクリック</li>
</ol>
<p>接続確認：</p>
<pre><code class="language-bash"># GitHub接続テスト
ssh -T git@github.com
# "Hi YOSHIHIDEShimoji! You've successfully authenticated..." と表示されれば成功
</code></pre>
<h3>6. dotfilesリポジトリのクローン</h3>
<pre><code class="language-bash"># サブモジュール付きでクローン
git clone --recursive git@github.com:YOSHIHIDEShimoji/dotfiles-mac.git ~/dotfiles-mac

# ディレクトリに移動
cd ~/dotfiles-mac
</code></pre>
<h3>7. 自動セットアップの実行</h3>
<pre><code class="language-bash"># bootstrapスクリプトを実行（シンボリックリンク作成 &amp; パッケージインストール）
./install/bootstrap.sh
</code></pre>
<p>これで全ての設定が完了します！</p>
<h2>前提条件の確認（既存環境の場合）</h2>
<h3>Homebrewの確認</h3>
<pre><code class="language-bash"># Homebrewがインストールされているか確認
brew --version

# インストールされていない場合は上記手順2を実行
</code></pre>
<h3>Gitの設定バックアップ</h3>
<pre><code class="language-bash"># 既存のGit設定をバックアップ
cp ~/.gitconfig ~/.gitconfig.backup 2&gt;/dev/null
</code></pre>
<h2>手動セットアップ手順（個別インストール）</h2>
<p>自動セットアップを使わず、個別にセットアップしたい場合の手順です。</p>
<h3>リポジトリのクローン（HTTPS版）</h3>
<pre><code class="language-bash"># SSH未設定の場合はHTTPSでクローン
git clone https://github.com/YOSHIHIDEShimoji/dotfiles-mac.git ~/dotfiles-mac
</code></pre>
<h3>個別コンポーネントのセットアップ</h3>
<h4>Zsh設定</h4>
<pre><code class="language-bash"># 既存の.zshrcをバックアップ
[ -f ~/.zshrc ] &amp;&amp; mv ~/.zshrc ~/.zshrc.backup

# シンボリックリンクを作成
ln -sf ~/dotfiles-mac/zsh/zshrc ~/.zshrc

# サブモジュール（プラグイン）を初期化
cd ~/dotfiles-mac
git submodule update --init --recursive

# 設定を適用
source ~/.zshrc
</code></pre>
<h4>Git設定</h4>
<pre><code class="language-bash"># グローバルGit設定
ln -sf ~/dotfiles-mac/git/gitconfig ~/.gitconfig
ln -sf ~/dotfiles-mac/git/gitignore_global ~/.gitignore_global
</code></pre>
<h4>Karabiner-Elements設定</h4>
<pre><code class="language-bash"># Karabiner-Elementsをインストール
brew install --cask karabiner-elements

# 設定ディレクトリを作成
mkdir -p ~/.config/karabiner

# 設定ファイルをリンク
ln -sf ~/dotfiles-mac/karabiner/karabiner.json ~/.config/karabiner/karabiner.json

# Karabiner-Elementsを起動
open -a "Karabiner-Elements"
</code></pre>
<h2>セットアップ後の確認</h2>
<h3>1. シンボリックリンクの確認</h3>
<pre><code class="language-bash"># リンクが正しく作成されているか確認
ls -la ~/.zshrc
ls -la ~/.gitconfig
ls -la ~/.config/karabiner/karabiner.json
</code></pre>
<h3>2. Zshプラグインの動作確認</h3>
<pre><code class="language-bash"># シンタックスハイライトが有効か確認（コマンドが色付きになる）
echo "test"

# 自動補完が有効か確認
git [TAB]
</code></pre>
<h3>3. Git設定の確認</h3>
<pre><code class="language-bash"># Git設定を確認
git config --list
</code></pre>
<h3>4. Homebrewパッケージの確認</h3>
<pre><code class="language-bash"># インストールされたパッケージを確認
brew list
brew list --cask
</code></pre>
<h3>5. zoxideのセットアップ</h3>
<pre><code class="language-bash"># zoxideをインストール（bootstrap.shで自動インストールされない場合）
brew install zoxide

# 動作確認（よく使うディレクトリに移動後）
z dotfiles  # ~/dotfiles-macに移動
</code></pre>
<hr>
<h1>Karabiner Configuration</h1>
<h2>Hyper Mode（左Control）の仕組み</h2>
<p>このKarabiner設定では、左Controlキーを押している間、特殊なナビゲーションモードが有効になります。</p>
<h3>基本変換</h3>

元のキー | 変換先
-- | --
Caps Lock | Left Control
Left Control（単独押し） | Left Control
Left Control + Key | Navigation Mode


<h4>大文字変換</h4>
<p>ナビゲーションモードでは、上記以外のアルファベットキーは全て大文字に変換されます。</p>
<ul>
<li><code>Ctrl + a</code> → <code>A</code></li>
<li><code>Ctrl + b</code> → <code>B</code></li>
<li>以下同様...</li>
</ul>
<h3>カスタマイズ方法</h3>
<p>新しいキーバインドを追加する場合：</p>
<pre><code class="language-json">{
    "conditions": [
        {
            "name": "left_control_nav_mode",
            "type": "variable_if",
            "value": 1
        }
    ],
    "from": {
        "key_code": "新しいキー",
        "modifiers": { "optional": ["shift", "command", "option"] }
    },
    "to": [{ "key_code": "変換先のキー" }],
    "type": "basic"
}
</code></pre>
<hr>
<h1>Zsh Functions Reference</h1>
<h2>ファイル・ディレクトリ操作</h2>
<h3><code>mkcd &lt;directory&gt;</code></h3>
<p>ディレクトリを作成して、そこに移動します。</p>
<pre><code class="language-bash">mkcd new_project  # new_projectを作成して移動
</code></pre>
<h3><code>cl [directory]</code></h3>
<p>指定ディレクトリ（デフォルト: ホーム）に移動してlsを実行。</p>
<pre><code class="language-bash">cl /usr/local  # /usr/localに移動してファイル一覧表示
</code></pre>
<h3><code>copyfile &lt;file&gt;</code></h3>
<p>ファイルの内容をクリップボードにコピー。</p>
<pre><code class="language-bash">copyfile ~/.zshrc  # .zshrcの内容をコピー
</code></pre>
<h3><code>copypath [file]</code></h3>
<p>ファイルの絶対パスをクリップボードにコピー。</p>
<pre><code class="language-bash">copypath .  # カレントディレクトリのパスをコピー
</code></pre>
<h2>Git関連</h2>
<h3><code>gbd</code></h3>
<p>現在のブランチを安全に削除（mainにチェックアウト後、ローカルとリモートを削除）。</p>
<pre><code class="language-bash">gbd  # 現在のブランチを削除
</code></pre>
<h3><code>ghopen [path]</code></h3>
<p>現在のディレクトリまたは指定パスをGitHubで開く。</p>
<pre><code class="language-bash">ghopen          # カレントディレクトリをGitHubで開く
ghopen src/     # srcディレクトリをGitHubで開く
</code></pre>
<h2>開発ツール</h2>
<h3><code>c &lt;file.c&gt; [args]</code></h3>
<p>Cファイルをコンパイルして実行。</p>
<pre><code class="language-bash">c hello.c          # hello.cをコンパイルして実行
c calc.c 10 20     # 引数付きで実行
</code></pre>
<h3><code>activate</code></h3>
<p>Python仮想環境をアクティベート（事前設定必要）。</p>
<pre><code class="language-bash">activate  # .venvをアクティベート
</code></pre>
<h2>Microsoft Office</h2>
<h3><code>word [filename]</code></h3>
<p>Word文書を作成/開く。</p>
<pre><code class="language-bash">word report       # report.docxを作成して開く
word memo.docx    # memo.docxを開く
</code></pre>
<h3><code>excel [filename]</code></h3>
<p>Excel文書を作成/開く。</p>
<pre><code class="language-bash">excel data        # data.xlsxを作成して開く
</code></pre>
<h3><code>powerpoint [filename]</code></h3>
<p>PowerPoint文書を作成/開く。</p>
<pre><code class="language-bash">powerpoint slides  # slides.pptxを作成して開く
</code></pre>
<h2>システム管理</h2>
<h3><code>update</code></h3>
<p>Homebrewパッケージを一括更新。</p>
<pre><code class="language-bash">update  # brew update, upgrade, cleanup, doctor実行
</code></pre>
<h3><code>rr</code></h3>
<p>~/.zshrcを再読み込み。</p>
<pre><code class="language-bash">rr  # 設定変更を即座に反映
</code></pre>
<h3><code>zsh_stats</code></h3>
<p>コマンド使用統計を表示（上位20個）。</p>
<pre><code class="language-bash">zsh_stats  # 最も使用頻度の高いコマンドを表示
</code></pre>
<h2>Web検索</h2>
<h3><code>web_search &lt;engine&gt; &lt;query&gt;</code></h3>
<p>ターミナルから直接Web検索。</p>
<pre><code class="language-bash">google dotfiles mac     # Googleで検索
github zsh plugins      # GitHubで検索
stackoverflow bash tips # Stack Overflowで検索
</code></pre>
<p>利用可能な検索エンジン：</p>
<ul>
<li>google, bing, brave, yahoo, duckduckgo</li>
<li>github, stackoverflow, npmjs</li>
<li>youtube, reddit</li>
<li>scholar（Google Scholar）</li>
<li>その他多数</li>
</ul>
<h2>ユーティリティ関数</h2>
<h3><code>omz_urlencode &lt;text&gt;</code></h3>
<p>テキストをURLエンコード（web_search関数で内部的に使用）。</p>
<pre><code class="language-bash">omz_urlencode "hello world"  # hello%20world
omz_urlencode "日本語"        # %E6%97%A5%E6%9C%AC%E8%AA%9E
</code></pre>
<h3><code>open_command &lt;file&gt;</code></h3>
<p>OS依存のファイルオープンコマンド（macOSではopen、Linuxではxdg-open）。</p>
<pre><code class="language-bash">open_command file.pdf     # PDFをデフォルトアプリで開く
open_command https://...  # URLをブラウザで開く
</code></pre>
<hr>
<h1>Tips and Tricks</h1>
<h2>生産性向上のコツ</h2>
<h3>1. エイリアスの活用</h3>
<pre><code class="language-bash"># よく使うディレクトリへのエイリアスを追加
echo 'alias proj="cd ~/Projects"' &gt;&gt; ~/dotfiles-mac/zsh/aliases.sh
rr  # 設定を再読み込み
</code></pre>
<h3>2. カスタム関数の作成</h3>
<pre><code class="language-bash"># 新しい関数を作成
cat &gt; ~/dotfiles-mac/zsh/functions/backup &lt;&lt; 'EOF'
# 指定ファイルをタイムスタンプ付きでバックアップ
backup() {
    cp "$1" "$1.$(date +%Y%m%d_%H%M%S).backup"
    echo "Backed up to: $1.$(date +%Y%m%d_%H%M%S).backup"
}
EOF

# 使用例
backup important.txt
</code></pre>
<h3>3. Git操作の効率化</h3>
<pre><code class="language-bash"># よく使うGitコマンドの組み合わせ
git ca "Quick commit"  # add all + commit
git pu                 # push
git lg                 # グラフ形式のログ
</code></pre>
<h3>4. 検索エンジンエイリアス</h3>
<pre><code class="language-bash"># 直接検索
google "zsh tips"
github "dotfiles"
stackoverflow "bash scripting"

# Duckduckgo Bang検索
wiki "Tokyo"      # Wikipedia検索
news "technology" # ニュース検索
image "cat"       # 画像検索
</code></pre>
<h3>5. カスタムテンプレートの活用</h3>
<pre><code class="language-bash"># Officeテンプレートの場所
ls ~/dotfiles-mac/templates/
# empty.docx, empty.xlsx, empty.pptx

# 独自のテンプレートを追加
cp ~/MyTemplates/report_template.docx ~/dotfiles-mac/templates/

# 関数を更新して新しいテンプレートを使用
echo 'report() {
    local filepath="$1"
    local template="$HOME/dotfiles-mac/templates/report_template.docx"
    [[ "$filepath" != *.docx ]] &amp;&amp; filepath="${filepath}.docx"
    [ ! -f "$filepath" ] &amp;&amp; cp "$template" "$filepath"
    open -a "Microsoft Word" "$filepath"
}' &gt; ~/dotfiles-mac/zsh/functions/report
</code></pre>
<h3>7. Chromeプロファイル切り替えスクリプト</h3>
<pre><code class="language-bash"># 個人用Chrome起動
~/dotfiles-mac/scripts/open_chrome_personal.sh

# 千葉大学用Chrome起動  
~/dotfiles-mac/scripts/open_chrome_chiba-u.sh

# エイリアスを追加して簡単に起動
echo 'alias chrome-personal="~/dotfiles-mac/scripts/open_chrome_personal.sh"' &gt;&gt; ~/dotfiles-mac/zsh/aliases.sh
echo 'alias chrome-work="~/dotfiles-mac/scripts/open_chrome_chiba-u.sh"' &gt;&gt; ~/dotfiles-mac/zsh/aliases.sh
rr
</code></pre>
<h3>8. Karabinerモードの活用</h3>
<ul>
<li>文章編集時：Ctrlを押しながらijklで快適にカーソル移動</li>
<li>プログラミング時：大文字の定数入力が簡単</li>
<li>ターミナル操作：Ctrl+yでEscapeが便利</li>
</ul>
<h2>よくある設定カスタマイズ</h2>
<h3>プロンプトの変更</h3>
<pre><code class="language-bash"># zsh/themes/my-zsh-themeを編集
echo "PROMPT='%F{green}➜ %F{cyan}%c%f '" &gt; ~/dotfiles-mac/zsh/themes/my-zsh-theme
rr
</code></pre>
<h3>新しいプラグインの追加</h3>
<pre><code class="language-bash">cd ~/dotfiles-mac/zsh/plugins
git submodule add https://github.com/example/plugin-name
rr
</code></pre>
<h3>Brewfileへのアプリ追加</h3>
<pre><code class="language-bash"># GUIアプリケーション
echo 'cask "notion"' &gt;&gt; ~/dotfiles-mac/install/Brewfile

# CLIツール
echo 'brew "neovim"' &gt;&gt; ~/dotfiles-mac/install/Brewfile
echo 'brew "zoxide"' &gt;&gt; ~/dotfiles-mac/install/Brewfile

# インストール
brew bundle --file=~/dotfiles-mac/install/Brewfile
</code></pre>
<h2>トラブルシューティング</h2>
<h3>インストール時の問題</h3>
<h4>Q: Xcode Command Line Toolsのインストールが失敗する</h4>
<pre><code class="language-bash"># 完全に削除してから再インストール
sudo rm -rf /Library/Developer/CommandLineTools
xcode-select --install
</code></pre>
<h4>Q: Homebrewのインストールでエラーが発生する</h4>
<pre><code class="language-bash"># M1/M2 Macの場合、PATHを手動で設定
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' &gt;&gt; ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
</code></pre>
<h4>Q: SSH接続でPermission deniedエラー</h4>
<pre><code class="language-bash"># SSH鍵の権限を確認
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub

# ssh-agentに鍵を追加
ssh-add ~/.ssh/id_ed25519
</code></pre>
<h4>Q: git cloneでサブモジュールが取得されない</h4>
<pre><code class="language-bash"># 既にクローン済みの場合
cd ~/dotfiles-mac
git submodule update --init --recursive
</code></pre>
<h3>設定関連の問題</h3>
<h4>Q: zshプラグインが読み込まれない</h4>
<pre><code class="language-bash"># サブモジュールを更新
cd ~/dotfiles-mac
git submodule update --init --recursive

# パーミッションを確認
chmod -R 755 ~/dotfiles-mac/zsh/plugins
</code></pre>
<h4>Q: Karabinerが反応しない</h4>
<ol>
<li>システム環境設定 → セキュリティとプライバシー → プライバシー</li>
<li>アクセシビリティでKarabiner-Elements.appとkarabiner_grabber、karabiner_observerを許可</li>
<li>入力監視でも同様に許可</li>
<li>Karabiner-Elementsを再起動</li>
</ol>
<h4>Q: 関数が認識されない</h4>
<pre><code class="language-bash"># functionsディレクトリのパスを確認
echo $fpath | grep functions

# 手動でautoload
autoload -Uz 関数名

# zshrcを再読み込み
source ~/.zshrc
</code></pre>
<h4>Q: エイリアスが効かない</h4>
<pre><code class="language-bash"># エイリアスが定義されているか確認
alias | grep エイリアス名

# aliases.shが読み込まれているか確認
cat ~/.zshrc | grep aliases.sh
</code></pre>
<h4>Q: Brewでインストールしたコマンドが見つからない</h4>
<pre><code class="language-bash"># PATHを確認
echo $PATH

# Homebrewのパスを追加（M1/M2 Mac）
export PATH="/opt/homebrew/bin:/opt/homebrew/sbin:$PATH"

# Intel Mac
export PATH="/usr/local/bin:/usr/local/sbin:$PATH"
</code></pre>
<hr>
<h2>📚 参考リンク</h2>
<ul>
<li><a href="https://zsh.sourceforge.io/Doc/">Zsh Documentation</a></li>
<li><a href="https://karabiner-elements.pqrs.org/docs/">Karabiner-Elements Documentation</a></li>
<li><a href="https://docs.brew.sh/">Homebrew Documentation</a></li>
<li><a href="https://dotfiles.github.io/">GitHub: dotfiles</a></li>
</ul>
<h2>🤝 貢献方法</h2>
<ol>
<li>このリポジトリをフォーク</li>
<li>機能ブランチを作成 (<code>git checkout -b feature/amazing-feature</code>)</li>
<li>変更をコミット (<code>git commit -m 'Add amazing feature'</code>)</li>
<li>ブランチをプッシュ (<code>git push origin feature/amazing-feature</code>)</li>
<li>Pull Requestを作成</li>
</ol>
<h2>📝 更新履歴</h2>
<p>定期的にdotfilesを更新して、最新の開発環境を維持しましょう。</p>
<pre><code class="language-bash">cd ~/dotfiles-mac
git pull origin main
./install/bootstrap.sh
</code></pre></body></html># dotfiles-mac Wiki

このWikiでは、dotfiles-macリポジトリの詳細な設定内容と使用方法を解説します。

## 📚 ドキュメント一覧

### セットアップガイド
- [[詳細セットアップガイド](https://claude.ai/chat/6ef295b3-076d-4f41-b515-50a092b60a68#detailed-setup-guide)](#detailed-setup-guide) - 手動セットアップと詳細設定
- [[トラブルシューティング](https://claude.ai/chat/6ef295b3-076d-4f41-b515-50a092b60a68#troubleshooting)](#troubleshooting) - よくある問題と解決方法

### 設定リファレンス
- [[Karabiner-Elements設定詳解](https://claude.ai/chat/6ef295b3-076d-4f41-b515-50a092b60a68#karabiner-configuration)](#karabiner-configuration) - キーバインドのカスタマイズ方法
- [[Zsh関数リファレンス](https://claude.ai/chat/6ef295b3-076d-4f41-b515-50a092b60a68#zsh-functions-reference)](#zsh-functions-reference) - 全関数の詳細説明
- [[エイリアス一覧](https://claude.ai/chat/6ef295b3-076d-4f41-b515-50a092b60a68#aliases-reference)](#aliases-reference) - 利用可能なエイリアス

### カスタマイズ
- [[Tips & Tricks](https://claude.ai/chat/6ef295b3-076d-4f41-b515-50a092b60a68#tips-and-tricks)](#tips-and-tricks) - 生産性を上げる使い方
- [[高度なカスタマイズ](https://claude.ai/chat/6ef295b3-076d-4f41-b515-50a092b60a68#advanced-customization)](#advanced-customization) - 独自の設定追加方法

---

# Detailed Setup Guide

## 完全な初期セットアップ手順

新しいMacで最初から環境を構築する場合の完全な手順です。

### 1. Xcode Command Line Tools のインストール
```bash
# Command Line Toolsをインストール（ダイアログが表示されます）
xcode-select --install
```

### 2. Homebrew のインストール
```bash
# Homebrewインストールスクリプトを実行
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### 3. Git インストールとPATH設定
```bash
# Homebrewでgitをインストール
brew install git

# PATHを設定（M1/M2 Macの場合）
export PATH="/opt/homebrew/bin:/opt/homebrew/sbin:$PATH"

# Intel Macの場合は以下を使用
# export PATH="/usr/local/bin:/usr/local/sbin:$PATH"
```

### 4. SSH鍵の生成とGitHub設定
```bash
# Ed25519 SSH鍵を生成（メールアドレスは自分のものに変更）
ssh-keygen -t ed25519 -C "g.y.shimoji@gmail.com"

# 公開鍵を表示（この内容をコピー）
cat ~/.ssh/id_ed25519.pub
```

### 5. GitHubにSSH鍵を登録
1. [[GitHub SSH Keys設定](https://github.com/settings/keys)](https://github.com/settings/keys)にアクセス
2. "New SSH key"をクリック
3. タイトルを入力（例: "MacBook Pro 2024"）
4. 上記でコピーした公開鍵を貼り付け
5. "Add SSH key"をクリック

接続確認：
```bash
# GitHub接続テスト
ssh -T git@github.com
# "Hi YOSHIHIDEShimoji! You've successfully authenticated..." と表示されれば成功
```

### 6. dotfilesリポジトリのクローン
```bash
# サブモジュール付きでクローン
git clone --recursive git@github.com:YOSHIHIDEShimoji/dotfiles-mac.git ~/dotfiles-mac

# ディレクトリに移動
cd ~/dotfiles-mac
```

### 7. 自動セットアップの実行
```bash
# bootstrapスクリプトを実行（シンボリックリンク作成 & パッケージインストール）
./install/bootstrap.sh
```

これで全ての設定が完了します！

## 前提条件の確認（既存環境の場合）

### Homebrewの確認
```bash
# Homebrewがインストールされているか確認
brew --version

# インストールされていない場合は上記手順2を実行
```

### Gitの設定バックアップ
```bash
# 既存のGit設定をバックアップ
cp ~/.gitconfig ~/.gitconfig.backup 2>/dev/null
```

## 手動セットアップ手順（個別インストール）

自動セットアップを使わず、個別にセットアップしたい場合の手順です。

### リポジトリのクローン（HTTPS版）
```bash
# SSH未設定の場合はHTTPSでクローン
git clone https://github.com/YOSHIHIDEShimoji/dotfiles-mac.git ~/dotfiles-mac
```

### 個別コンポーネントのセットアップ

#### Zsh設定
```bash
# 既存の.zshrcをバックアップ
[ -f ~/.zshrc ] && mv ~/.zshrc ~/.zshrc.backup

# シンボリックリンクを作成
ln -sf ~/dotfiles-mac/zsh/zshrc ~/.zshrc

# サブモジュール（プラグイン）を初期化
cd ~/dotfiles-mac
git submodule update --init --recursive

# 設定を適用
source ~/.zshrc
```

#### Git設定
```bash
# グローバルGit設定
ln -sf ~/dotfiles-mac/git/gitconfig ~/.gitconfig
ln -sf ~/dotfiles-mac/git/gitignore_global ~/.gitignore_global
```

#### Karabiner-Elements設定
```bash
# Karabiner-Elementsをインストール
brew install --cask karabiner-elements

# 設定ディレクトリを作成
mkdir -p ~/.config/karabiner

# 設定ファイルをリンク
ln -sf ~/dotfiles-mac/karabiner/karabiner.json ~/.config/karabiner/karabiner.json

# Karabiner-Elementsを起動
open -a "Karabiner-Elements"
```

## セットアップ後の確認

### 1. シンボリックリンクの確認
```bash
# リンクが正しく作成されているか確認
ls -la ~/.zshrc
ls -la ~/.gitconfig
ls -la ~/.config/karabiner/karabiner.json
```

### 2. Zshプラグインの動作確認
```bash
# シンタックスハイライトが有効か確認（コマンドが色付きになる）
echo "test"

# 自動補完が有効か確認
git [TAB]
```

### 3. Git設定の確認
```bash
# Git設定を確認
git config --list
```

### 4. Homebrewパッケージの確認
```bash
# インストールされたパッケージを確認
brew list
brew list --cask
```

### 5. zoxideのセットアップ
```bash
# zoxideをインストール（bootstrap.shで自動インストールされない場合）
brew install zoxide

# 動作確認（よく使うディレクトリに移動後）
z dotfiles  # ~/dotfiles-macに移動
```

---

# Karabiner Configuration

## Hyper Mode（左Control）の仕組み

このKarabiner設定では、左Controlキーを押している間、特殊なナビゲーションモードが有効になります。

### 基本変換
| 元のキー | 変換先 |
|---------|--------|
| Caps Lock | Left Control |
| Left Control（単独押し） | Left Control |
| Left Control + Key | Navigation Mode |

### ナビゲーションモードのキーバインド

#### 移動系
| キー | 動作 | 説明 |
|------|------|------|
| `Ctrl + i` | ↑ | カーソル上移動 |
| `Ctrl + j` | ← | カーソル左移動 |
| `Ctrl + k` | ↓ | カーソル下移動 |
| `Ctrl + l` | → | カーソル右移動 |
| `Ctrl + u` | Cmd + ← | 行頭へ移動 |
| `Ctrl + o` | Cmd + → | 行末へ移動 |

#### 編集系
| キー | 動作 | 説明 |
|------|------|------|
| `Ctrl + h` | Enter | 改行 |
| `Ctrl + n` | Backspace | 後方削除 |
| `Ctrl + m` | Delete | 前方削除 |
| `Ctrl + y` | Escape | エスケープ |

#### 大文字変換
ナビゲーションモードでは、上記以外のアルファベットキーは全て大文字に変換されます。
- `Ctrl + a` → `A`
- `Ctrl + b` → `B`
- 以下同様...

### カスタマイズ方法

新しいキーバインドを追加する場合：

```json
{
    "conditions": [
        {
            "name": "left_control_nav_mode",
            "type": "variable_if",
            "value": 1
        }
    ],
    "from": {
        "key_code": "新しいキー",
        "modifiers": { "optional": ["shift", "command", "option"] }
    },
    "to": [{ "key_code": "変換先のキー" }],
    "type": "basic"
}
```

---

# Zsh Functions Reference

## ファイル・ディレクトリ操作

### `mkcd <directory>`
ディレクトリを作成して、そこに移動します。
```bash
mkcd new_project  # new_projectを作成して移動
```

### `cl [directory]`
指定ディレクトリ（デフォルト: ホーム）に移動してlsを実行。
```bash
cl /usr/local  # /usr/localに移動してファイル一覧表示
```

### `copyfile <file>`
ファイルの内容をクリップボードにコピー。
```bash
copyfile ~/.zshrc  # .zshrcの内容をコピー
```

### `copypath [file]`
ファイルの絶対パスをクリップボードにコピー。
```bash
copypath .  # カレントディレクトリのパスをコピー
```

## Git関連

### `gbd`
現在のブランチを安全に削除（mainにチェックアウト後、ローカルとリモートを削除）。
```bash
gbd  # 現在のブランチを削除
```

### `ghopen [path]`
現在のディレクトリまたは指定パスをGitHubで開く。
```bash
ghopen          # カレントディレクトリをGitHubで開く
ghopen src/     # srcディレクトリをGitHubで開く
```

## 開発ツール

### `c <file.c> [args]`
Cファイルをコンパイルして実行。
```bash
c hello.c          # hello.cをコンパイルして実行
c calc.c 10 20     # 引数付きで実行
```

### `activate`
Python仮想環境をアクティベート（事前設定必要）。
```bash
activate  # .venvをアクティベート
```

## Microsoft Office

### `word [filename]`
Word文書を作成/開く。
```bash
word report       # report.docxを作成して開く
word memo.docx    # memo.docxを開く
```

### `excel [filename]`
Excel文書を作成/開く。
```bash
excel data        # data.xlsxを作成して開く
```

### `powerpoint [filename]`
PowerPoint文書を作成/開く。
```bash
powerpoint slides  # slides.pptxを作成して開く
```

## システム管理

### `update`
Homebrewパッケージを一括更新。
```bash
update  # brew update, upgrade, cleanup, doctor実行
```

### `rr`
~/.zshrcを再読み込み。
```bash
rr  # 設定変更を即座に反映
```

### `zsh_stats`
コマンド使用統計を表示（上位20個）。
```bash
zsh_stats  # 最も使用頻度の高いコマンドを表示
```

## Web検索

### `web_search <engine> <query>`
ターミナルから直接Web検索。
```bash
google dotfiles mac     # Googleで検索
github zsh plugins      # GitHubで検索
stackoverflow bash tips # Stack Overflowで検索
```

利用可能な検索エンジン：
- google, bing, brave, yahoo, duckduckgo
- github, stackoverflow, npmjs
- youtube, reddit
- scholar（Google Scholar）
- その他多数

## ユーティリティ関数

### `omz_urlencode <text>`
テキストをURLエンコード（web_search関数で内部的に使用）。
```bash
omz_urlencode "hello world"  # hello%20world
omz_urlencode "日本語"        # %E6%97%A5%E6%9C%AC%E8%AA%9E
```

### `open_command <file>`
OS依存のファイルオープンコマンド（macOSではopen、Linuxではxdg-open）。
```bash
open_command file.pdf     # PDFをデフォルトアプリで開く
open_command https://...  # URLをブラウザで開く
```

---

# Tips and Tricks

## 生産性向上のコツ

### 1. エイリアスの活用
```bash
# よく使うディレクトリへのエイリアスを追加
echo 'alias proj="cd ~/Projects"' >> ~/dotfiles-mac/zsh/aliases.sh
rr  # 設定を再読み込み
```

### 2. カスタム関数の作成
```bash
# 新しい関数を作成
cat > ~/dotfiles-mac/zsh/functions/backup << 'EOF'
# 指定ファイルをタイムスタンプ付きでバックアップ
backup() {
    cp "$1" "$1.$(date +%Y%m%d_%H%M%S).backup"
    echo "Backed up to: $1.$(date +%Y%m%d_%H%M%S).backup"
}
EOF

# 使用例
backup important.txt
```

### 3. Git操作の効率化
```bash
# よく使うGitコマンドの組み合わせ
git ca "Quick commit"  # add all + commit
git pu                 # push
git lg                 # グラフ形式のログ
```

### 4. 検索エンジンエイリアス
```bash
# 直接検索
google "zsh tips"
github "dotfiles"
stackoverflow "bash scripting"

# Duckduckgo Bang検索
wiki "Tokyo"      # Wikipedia検索
news "technology" # ニュース検索
image "cat"       # 画像検索
```

### 5. カスタムテンプレートの活用
```bash
# Officeテンプレートの場所
ls ~/dotfiles-mac/templates/
# empty.docx, empty.xlsx, empty.pptx

# 独自のテンプレートを追加
cp ~/MyTemplates/report_template.docx ~/dotfiles-mac/templates/

# 関数を更新して新しいテンプレートを使用
echo 'report() {
    local filepath="$1"
    local template="$HOME/dotfiles-mac/templates/report_template.docx"
    [[ "$filepath" != *.docx ]] && filepath="${filepath}.docx"
    [ ! -f "$filepath" ] && cp "$template" "$filepath"
    open -a "Microsoft Word" "$filepath"
}' > ~/dotfiles-mac/zsh/functions/report
```

### 7. Chromeプロファイル切り替えスクリプト
```bash
# 個人用Chrome起動
~/dotfiles-mac/scripts/open_chrome_personal.sh

# 千葉大学用Chrome起動  
~/dotfiles-mac/scripts/open_chrome_chiba-u.sh

# エイリアスを追加して簡単に起動
echo 'alias chrome-personal="~/dotfiles-mac/scripts/open_chrome_personal.sh"' >> ~/dotfiles-mac/zsh/aliases.sh
echo 'alias chrome-work="~/dotfiles-mac/scripts/open_chrome_chiba-u.sh"' >> ~/dotfiles-mac/zsh/aliases.sh
rr
```

### 8. Karabinerモードの活用
- 文章編集時：Ctrlを押しながらijklで快適にカーソル移動
- プログラミング時：大文字の定数入力が簡単
- ターミナル操作：Ctrl+yでEscapeが便利

## よくある設定カスタマイズ

### プロンプトの変更
```bash
# zsh/themes/my-zsh-themeを編集
echo "PROMPT='%F{green}➜ %F{cyan}%c%f '" > ~/dotfiles-mac/zsh/themes/my-zsh-theme
rr
```

### 新しいプラグインの追加
```bash
cd ~/dotfiles-mac/zsh/plugins
git submodule add https://github.com/example/plugin-name
rr
```

### Brewfileへのアプリ追加
```bash
# GUIアプリケーション
echo 'cask "notion"' >> ~/dotfiles-mac/install/Brewfile

# CLIツール
echo 'brew "neovim"' >> ~/dotfiles-mac/install/Brewfile
echo 'brew "zoxide"' >> ~/dotfiles-mac/install/Brewfile

# インストール
brew bundle --file=~/dotfiles-mac/install/Brewfile
```

## トラブルシューティング

### インストール時の問題

#### Q: Xcode Command Line Toolsのインストールが失敗する
```bash
# 完全に削除してから再インストール
sudo rm -rf /Library/Developer/CommandLineTools
xcode-select --install
```

#### Q: Homebrewのインストールでエラーが発生する
```bash
# M1/M2 Macの場合、PATHを手動で設定
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

#### Q: SSH接続でPermission deniedエラー
```bash
# SSH鍵の権限を確認
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub

# ssh-agentに鍵を追加
ssh-add ~/.ssh/id_ed25519
```

#### Q: git cloneでサブモジュールが取得されない
```bash
# 既にクローン済みの場合
cd ~/dotfiles-mac
git submodule update --init --recursive
```

### 設定関連の問題

#### Q: zshプラグインが読み込まれない
```bash
# サブモジュールを更新
cd ~/dotfiles-mac
git submodule update --init --recursive

# パーミッションを確認
chmod -R 755 ~/dotfiles-mac/zsh/plugins
```

#### Q: Karabinerが反応しない
1. システム環境設定 → セキュリティとプライバシー → プライバシー
2. アクセシビリティでKarabiner-Elements.appとkarabiner_grabber、karabiner_observerを許可
3. 入力監視でも同様に許可
4. Karabiner-Elementsを再起動

#### Q: 関数が認識されない
```bash
# functionsディレクトリのパスを確認
echo $fpath | grep functions

# 手動でautoload
autoload -Uz 関数名

# zshrcを再読み込み
source ~/.zshrc
```

#### Q: エイリアスが効かない
```bash
# エイリアスが定義されているか確認
alias | grep エイリアス名

# aliases.shが読み込まれているか確認
cat ~/.zshrc | grep aliases.sh
```

#### Q: Brewでインストールしたコマンドが見つからない
```bash
# PATHを確認
echo $PATH

# Homebrewのパスを追加（M1/M2 Mac）
export PATH="/opt/homebrew/bin:/opt/homebrew/sbin:$PATH"

# Intel Mac
export PATH="/usr/local/bin:/usr/local/sbin:$PATH"
```

---

## 📚 参考リンク

- [[Zsh Documentation](https://zsh.sourceforge.io/Doc/)](https://zsh.sourceforge.io/Doc/)
- [[Karabiner-Elements Documentation](https://karabiner-elements.pqrs.org/docs/)](https://karabiner-elements.pqrs.org/docs/)
- [[Homebrew Documentation](https://docs.brew.sh/)](https://docs.brew.sh/)
- [[GitHub: dotfiles](https://dotfiles.github.io/)](https://dotfiles.github.io/)

## 🤝 貢献方法

1. このリポジトリをフォーク
2. 機能ブランチを作成 (`git checkout -b feature/amazing-feature`)
3. 変更をコミット (`git commit -m 'Add amazing feature'`)
4. ブランチをプッシュ (`git push origin feature/amazing-feature`)
5. Pull Requestを作成

## 📝 更新履歴

定期的にdotfilesを更新して、最新の開発環境を維持しましょう。

```bash
cd ~/dotfiles-mac
git pull origin main
./install/bootstrap.sh
```