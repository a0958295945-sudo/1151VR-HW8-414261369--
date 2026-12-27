1.專案截圖
2.github 連結
https://github.com/a0958295945-sudo/1151VR-HW8-414261369--
3.youtube 連結
https://youtu.be/SpFms1TJLz8
4.說明 :
1. 使用 Unity 6.3LTS 建立 2D 專案,匯入貓、旗子、雲朵、背景素材。
2. 建立 GameScene,擺放背景、角色、雲梯與終點旗。
3. 角色加入 Rigidbody2D(Gravity Scale3、凍結 Z 軸旋轉)與 Circle Collider 2D。
4. 雲朵加入 Box Collider2D、Rigidbody2D(Static)與 Platform Effector 2D,可從下
方穿
過並站上去。
5.旗子加入 Box Collider 2D(Is Trigger),Tag 設為 Finish。
6.用 cat_walk1~3 製作 Walk 動畫,以 isWalking 參數切換 Idle 與 Walk。
7. PlayerController.cs 控制移動、跳躍、翻轉與過關;CameraFollow.cs 讓相機跟隨
角色高
度。
8. 建立 ClearScene,由 ClearDirector.cs 偵測點擊後回到 GameScene。
