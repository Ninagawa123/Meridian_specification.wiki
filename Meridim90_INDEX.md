Meridian90改_220720
|Index|内容|数値の意味|型|備考|
|:----|:----|:----|:----|:----|
|0|Master_command|サイズフォーマットとコマンド|short|デフォルトは90|
|1|シーケンシャルカウンタ|フレーム同期確認用インクリメント|short| -30,000~+29,999|
|2|IMU:acc_x|加速度x|short| |
|3|IMU:acc_y|加速度y|short| |
|4|IMU:acc_z|加速度z|short| |
|5|IMU:gyro_x|ジャイロx|short| |
|6|IMU:gyro_y|ジャイロy|short| |
|7|IMU:gyro_z|ジャイロz|short| |
|8|IMU:mag_x|磁気コンパスx|short| |
|9|IMU:mag_y|磁気コンパスy|short| |
|10|IMU:mag_z|磁気コンパスz|short| |
|11|IMU:temp|温度|short| |
|12|IMU:ROLL|DMP推定ロール軸(小数点２位までx100)|short| |
|13|IMU:PITCH|DMP推定ピッチ軸(小数点２位までx100)|short| |
|14|IMU:YAW|DMP推定ヨー軸(小数点２位までx100)|short| |
|15|Controller Button|ボタンデータ1|short| |
|16|Controller Stick Left|ボタンアナログ1|short| |
|17|Controller Stick Right|ボタンアナログ2|short| |
|18|L2, R2 Analog|ボタンアナログ3|short| |
|19|モーション設定| | |モーションのフレーム数とイージング|
|20|[ID L0] Servo Command|0:poweroff 1:poweron etc...|short|ベンダー情報も入れ、値の書式を指定可能に|
|21|[ID L0] Servo Data|(degree小数点２位までx100)|short| |
|22|[ID L1] Servo Command| |short| |
|23|[ID L1] Servo Data| |short| |
|24|[ID L2] Servo Command| |short| |
|25|[ID L2] Servo Data| |short| |
|26|[ID L3] Servo Command| |short| |
|27|[ID L3] Servo Data| |short| |
|28|[ID L4] Servo Command| |short| |
|29|[ID L4] Servo Data| |short| |
|30|[ID L5] Servo Command| |short| |
|31|[ID L5] Servo Data| |short| |
|32|[ID L6] Servo Command| |short| |
|33|[ID L6] Servo Data| |short| |
|34|[ID L7] Servo Command| |short| |
|35|[ID L7] Servo Data| |short| |
|36|[ID L8] Servo Command| |short| |
|37|[ID L8] Servo Data| |short| |
|38|[ID L9] Servo Command| |short| |
|39|[ID L9] Servo Data| |short| |
|40|[ID L10] Servo Command| |short| |
|41|[ID L10] Servo Data| |short| |
|42|[ID L11] Servo Command| |short| |
|43|[ID L11] Servo Data| |short| |
|44|[ID L12] Servo Command| |short| |
|45|[ID L12] Servo Data| |short| |
|46|[ID L13] Servo Command| |short| |
|47|[ID L13] Servo Data| |short| |
|48|[ID L14] Servo Command| |short| |
|49|[ID L14] Servo Data| |short| |
|50|[ID R0] Servo Command| |short| |
|51|[ID R0] Servo Data| |short| |
|52|[ID R1] Servo Command| |short| |
|53|[ID R1] Servo Data| |short| |
|54|[ID R2] Servo Command| |short| |
|55|[ID R2] Servo Data| |short| |
|56|[ID R3] Servo Command| |short| |
|57|[ID R3] Servo Data| |short| |
|58|[ID R4] Servo Command| |short| |
|59|[ID R4] Servo Data| |short| |
|60|[ID R5] Servo Command| |short| |
|61|[ID R5] Servo Data| |short| |
|62|[ID R6] Servo Command| |short| |
|63|[ID R6] Servo Data| |short| |
|64|[ID R7] Servo Command| |short| |
|65|[ID R7] Servo Data| |short| |
|66|[ID R8] Servo Command| |short| |
|67|[ID R8] Servo Data| |short| |
|68|[ID R9] Servo Command| |short| |
|69|[ID R9] Servo Data| |short| |
|70|[ID R10] Servo Command| |short| |
|71|[ID R10] Servo Data| |short| |
|72|[ID R11] Servo Command| |short| |
|73|[ID R11] Servo Data| |short| |
|74|[ID R12] Servo Command| |short| |
|75|[ID R12] Servo Data| |short| |
|76|[ID R13] Servo Command| |short| |
|77|[ID R13] Servo Data| |short| |
|78|[ID R14] Servo Command| |short| |
|79|[ID R14] Servo Data| |short| |
|80|free| |short| |
|81|free| |short| |
|82|free| |short| |
|83|free| |short| |
|84|free| |short| |
|85|free| |short| |
|86|free| |short| |
|87|free| |short| |
|※LEN-2|ERROR CODE|エラーコードを格納|short|アドレスはデータ長さ-2, 内容定義は次シート|
|※LEN-1|CHECK SUM| |short|アドレスはデータ長さ-1, 内容定義は次シート|
|90|COBS|ユーザー使用不可|short|COBS処理等で使用予定|
|91|COBS|ユーザー使用不可|short|COBS処理等で使用予定|

