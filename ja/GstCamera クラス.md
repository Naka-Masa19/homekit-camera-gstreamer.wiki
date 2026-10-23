`GstCamera(source: str | Callable[[], Gst.Bin], options ...)`

- `source`\
`source`にcallableを渡す場合、呼び出すたびに独立した新しいエレメントチェーン（`Gst.Bin`）を構築して返す必要があります。同じインスタンスを使い回すと、既に別のパイプラインに追加されているエレメントを再利用しようとしてエラーになります。

- `options`
    - `options[“video”][“codec”]`\
エンコーダーが対応するプロファイル/レベルのみを列挙してください。
    - `options[“video”][“resolutions”]`\
HomeKitへ宣言する解像度一覧
    - `options[“stream_count”]`\
マルチストリーミングの上限\
ソースが排他的な場合は1にしてください。
> カメラ設定を変更しても反映されない場合は、ホームアプリからアクセサリを一度削除して再登録してください。

***

- `GstCamera.pre_encoder_format` (`str | None`)\
エンコーダーに入力するフォーマット

- `GstCamera.encoder_properties` (`dict | Gst.Structure | None`)\
エンコーダ要素に渡すプロパティ\
(e.g.)
    - `GstCamera.encoder_properties = {“allow-frame-reordering”: False, “bitrate”: 4500}`
    - `GstCamera.encoder_properties[“bitrate”] = 4000`

- `GstCamera.snapshot_warmup_frames` (`int`)\
スナップショット撮影時にスキップするフレーム数

- `GstCamera.ignore_reconfig` (`bool`)\
HomeKitからのストリーミング中のストリーム再設定を無視する

- `GstCamera.ignore_h264_level` (`bool`)\
HomeKitからのH.264のレベルの要求を無視する
