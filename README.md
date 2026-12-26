# AccessorLaneBerth | GLBの未参照vertex laneだけを除去

[配布ZIPをダウンロード](./AccessorLaneBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


English（配布ZIP内: README.en.md） · Blender実描画比較（配布ZIP内: examples/native/comparison.png） · 検証記録（配布ZIP内: docs/VERIFICATION.md） · [MIT](LICENSE)

ゲーム用GLBの頂点attributeを複数まとめたinterleaved bufferView。編集・再出力でstrideに未使用の隙間が残ることがあります。AccessorLaneBerthは、そのviewの全accessorが参照する4-byte laneだけを元の順番で詰め、元attributeの値・型・bit列・共有関係を変えずにBINを縮小する無料オフラインCLIです。

たとえば合成テクスチャつきメッシュでは stride64 の position@0、normal@16、UV@32、color@48 を stride36 の position@0、normal@12、UV@24、color@32 へ変更。型の縮小・量子化・頂点溶接は行いません。

## 使い方

Python 3.10以上、標準ライブラリのみ（本体）。合成例生成と検証には別途Pillow、Blender 4.3.2、Godot 4.8を使用。通信・アカウント・有料API不要。

```sh
python accessorlane.py examples/basic/source.glb my-copy
python accessorlane.py examples/packed/source.glb my-hold
python accessorlane.py examples/split/source.glb my-copy2 --view 2 --view 3
```

- 既存の出力フォルダは上書き不可。PASSは `compacted.glb` と `receipt.json`、HOLD（終了2）はreceiptのみ。原本は変更しません。
- 既定は圧縮できる全view。 `--view INDEX` は0始まりのbufferView番号、複数回指定可。明示対象に不成立が1件でもあれば全件HOLD。各viewの判定理由、旧/新stride、lane、accessor offset/全属性所有者、削除BIN byteとGLB全体サイズ差、再読込hashをreceiptに記録。
- BINとGLB全体の両方が縮小したときだけPASS。穴がないなどの例はHOLD。JSONは等価値を持つ形式に再シリアライズするので、ファイル全体の削減量とBINのみの削減量は分けて表示します。
- 元と新のattribute要素は全byte再比較。選択viewの残すlane内の未参照部分byteも維持。非選択view、view間の未参照gap、BIN末尾paddingはそのまま。index/texture/animation/morphなどの非選択viewはbyteOffsetだけが必要に応じて移動し、中身は変更しません。

## 技術

glTF 2.0のvertex attributeではaccessor.byteOffsetとbufferView.byteStrideを4-byte境界に整列する必要があります。各accessorの1レコード内のbyte区間を求め、その区間と交差する4-byte laneを全所有者について集めます。複数accessorが同じlaneを共有する場合は和集合を取ります。選択されたlaneだけを既存順に詰め、旧lane番号から新lane番号への写像でoffsetを求めます。stride=4×残すlane数。各attributeは元のtypeとcount、componentType、normalized、min/maxを維持します。

元順に4-byte laneを除去する方式の範囲では、いずれかのattributeに必要なlaneは絶対に消せず、他のlaneは全て除去できるので最小のstrideです（他方式の全体最適解ではありません）。例えば3/6-byte要素の最終laneは欠けたbyteも元通り。選択viewはfull-record（長さ=count×stride）を要求するため削除量は4の倍数で、後続viewのalignmentを壊しません。

Khronos glTF仕様の既存機能であり、glTF Transformはinterleaved/separate vertex layoutや一般的最適化を提供しています。本作の差分は**既存view単位・元順lane削除のみに限定**し、部分lane・重複lane・他viewとBINのgapを含めてbyte保全を明示検証すること。ColorStride型のRGBA型変換やSparseMorph型のsparse化は行いません。glTF Transformとの削減率/速度の比較は未実施です。

## 対象と制約

- 1つの埋込BINのみ、GLB2.0（JSON＋BIN）、4-byte整列・相互非重複view、明示ARRAY_BUFFER target＋byteStride（4..252、4の倍数）、すべてのaccessor countが共通の完全レコードlayout。
- 選択側はglTF coreのPOSITION/NORMAL/TANGENT/TEXCOORD/ COLOR/JOINTS/WEIGHTSの対応型。sourceに不明な属性所有者・未使用accessor・partial record・matrix/sparse・非vertex参照がある場合はそのview HOLD。extensions/extras、未知core属性、外部URI、重複view範囲、不正alignment/range等は全体HOLD。
- 非選択のcore morph、animation、skin、埋込PNG/JPEGなどは対応するview byteを保持。skinの実変形、Khronos Validatorによる全仕様検査、未知renderer、実制作ファイルでの削減頻度・処理速度は未検証。全GLB適合sanitizerではありません。
- 64MiB以下、JSON8MiB以下、配列8192件以下、lane仕事量上限800万。原本の不要gapは最小stride証明と別なので削除しません。

合成14例中10 PASS/4 HOLD。11view、1,195要素・11,536 byte再比較。BIN18,560B、GLB18,584B削減。最大stride252→52の例はBIN12,600B削減。BlenderとGodot両方で実mesh335頂点・14instance、実UV/カラー・画像・アニメ・shape key一致、CPU実描画2対18,432 RGBA画素完全一致。独立1000layout、609,225部分集合、27,511要素・202,256 byte、非選択1652view一致。

```sh
python -B tests/oracle.py
python -B tests/verify_release.py fresh-examples
```

すべて自作合成ジオメトリ・画像・無音transform animation。第三者素材なし。
