# RestBlendDock — RESETの修正で、別のブレンドを壊さない

[配布ZIPをダウンロード](./RestBlendDock-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Godot AnimationTreeの決定的ブレンドでは、一方のアニメーションに存在しないスカラートラックは、RESETの初期値（RESETキーもなければ0）として扱われます。共有のRESET値を変更すれば複数のブレンドを一度に直せますが、必要な休止姿勢や別の演出まで変えることがあります。

RestBlendDockは、複数のブレンド比で要求する数値窓、休止時の要求範囲、許可済みのRESET候補と欠損トラックへの定数追加候補を照合。既存の通常アニメーショントラックを変更せず、最少変更数の案を示します。

English（配布ZIP内: `README.en.md`） · 実測照合票（配布ZIP内: `examples/repair-card.pdf`） · 方法と比較（配布ZIP内: `METHODS.md`） · 検証（配布ZIP内: `VERIFICATION.md`） · [MIT](LICENSE)

## すぐ試す

ZIPを展開しPython3.10以降（標準ライブラリだけ）で実行。

    python3 restblenddock.py examples/rest-windows.json
    python3 restblenddock.py examples/resolved.json --output my-plan.json
    python3 restblenddock.py examples/budget.json
    python3 restblenddock.py examples/remove-reset.json
    python3 restblenddock.py examples/cycle-hold.json

- glow：RESETの0を保ち、Idleに定数4の1トラックを追加。Inspect側はそのまま。
- lift：RESET省略時はブレンドの既定値0で、シーンの4とは違う。明示RESET=4の1変更で2つのブレンドが直る。コスト上限2では、REST=4のシーン値を維持しつつIdle/Inspectの個別フィラー2件に切り替える。
- tilt：シーン値9だがRESETなしの欠損補間は0。休止要求9と欠損ブレンド0を守るためRESETを追加しない。
- phase：同じRESETでは相反する要求を満たせない。主例全体はHOLD。resolvedでは許可されたIdleフィラーを1つ追加して全項目成立、旧8指摘→0、7変更、総コスト13。
- remove-reset：明示的に許可されたRESETトラック除去により、直接RESET再生で元シーン値7を保ちつつ欠損ブレンド0を実現。
- cycle-hold：各ペアは0と2の補完関係で成立できるが、3クリップ奇数閉路では全体解なし。

## Godot実物（4.8）

`examples/godot/project.godot` をGodot 4.8で開き、実行（F5）。合成ライブラリの10保存シーンを開き、AnimationTreeの全ペア×5比率を実際に評価してから確認結果を表示します。各 `scenes/*-before.tscn` と `*-after.tscn` をEditorで開いてPlayerのAnimationLibrary（RESET・Idle・Focus・Inspect・Fade）とTreeのBlend2を確認。Meter_* は数値の見本プロパティ。HOLD項目はafter例でも変更せず、READY項目だけを比較用に編集しています。主例HOLD時、実案件全体の自動適用を意味しません。

実案件では、自分の現在のトラック/許可候補をJSONに記述し、結果をAnimationPlayerの定数キーへ手動反映してください。既存プロジェクトを自動編集しません。RESETキーを削除する選択は、利用者がnullを変更候補に明記した場合だけ可能。通常clipの既存キーは変更不可。ユーザーの意図に反する未知のブレンドや既存RESET値を勝手に修正しません。

## 入力

- clips：2〜8個の名前、RESETは予約名。properties：1〜16件。
- `scene`：保存された中立シーン値。 `reset`：現在のRESET値（整数またはnull=未収録）。 `reset_choices`：許可する value,cost の組（現状0、変更は1以上）。通常clipのtracksは全clip名→現在値（nullなら未収録）。fillersはnullのclipだけを対象に、未収録のままのnull,cost 0と許可する定数値・変更コスト。候補は各1〜8個。どれか1通常clipには既存トラック必須（AnimationMixerのキャッシュに入るため）。
- rest：[下限,上限]は直接RESET再生後の中立値に対する要求。RESETキーなしはscene値、ありはそのキー値。ブレンド初期値と異なることに注意。
- tests：left/rightは別clip、weight_quarters 0〜4（右clipの重み、2=半々）、range_quartersは値を4倍した閉区間。例 [24,24]は実値6を要求。各プロパティ1〜30条件。track/scene/rest値は整数-128..128、range_quartersは-512..512。
- budget（任意）はプロパティ単位の総編集コスト上限。最少編集数→最少コスト→RESETと入力clip順の値（null、昇順）で同値解を選択。未列挙の値やトラックは作らない。HOLDは正常診断で、無理に緩和しない。

対象はGodot 4.8のdeterministic=true、Blend2、フィルタなし、単一AnimationLibrary、各プロパティはfloat・時刻0の定数1キー、通常の連続値トラック。動きのあるキーフレーム、多層BlendTree、加算、Discrete/Capture、ベクトル・角度・骨・リソース混合、イベント、音声/音楽、未キャッシュプロパティ、エディタのReset On Save実処理、他Godot版、GPU描画や演出品質は検証対象外。ここでのrestは実測した**AnimationPlayerでのRESET直接再生**であり、保存自動化の保証ではありません。全データ架空、オフライン。
