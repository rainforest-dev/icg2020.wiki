[[https://github.com/r08521610/icg2020/blob/wiki/images/images/final_project/cover.png]]
* Demo Video

[![Demo Video](https://img.youtube.com/vi/b2NoBMs_OeI/0.jpg)](https://www.youtube.com/watch?v=b2NoBMs_OeI)
## Characters Animators and Animations
* Animator 透過 Parameters 的變化自動切換 States。
* 而一些動畫特殊時間點需執行的動作（譬如攻擊結束傷害判定）則透過 Animation Events 觸發。
[[https://github.com/r08521610/icg2020/blob/wiki/images/images/final_project/animator.png]]

## Design Pattern
### Attack Behavior
[[https://github.com/r08521610/icg2020/blob/wiki/images/images/final_project/UML/attack_behavior.png]]
#### 實作細節
* 遠距
[[https://github.com/r08521610/icg2020/blob/wiki/images/images/final_project/scripts_detail/gun_attack_behavior_detail.png]]
* 近距
[[https://github.com/r08521610/icg2020/blob/wiki/images/images/final_project/scripts_detail/sword_attack_behavior_detail.png]]
* Attack Behavior 只負責攻擊動作及攻擊判定；傷害則交由 Weapon Entity 實作，保留擴充不同類型、特性、參數武器的彈性。
### Entity
* 在 Weapon Entity, 我試著使用設計模式 Hooks and Anchors 使其在繼承的子物件去決定各個函式的行為；而上層物件決定函示執行的邏輯及時機。
[[https://github.com/r08521610/icg2020/blob/wiki/images/images/final_project/UML/entity.png]]
#### 實作細節
[[https://github.com/r08521610/icg2020/blob/wiki/images/images/final_project/scripts_detail/weapon_entity_detail.png]]
### Game, GameScene, Player and Player Behavior
* 遊戲及玩家使用設計模式 Observer 以達到介面跟遊戲邏輯分離，降低程式間依賴性。
#### Game and GameScene
[[https://github.com/r08521610/icg2020/blob/wiki/images/images/final_project/UML/game__game_scene.png]]
##### 實作細節
[[https://github.com/r08521610/icg2020/blob/wiki/images/images/final_project/scripts_detail/game_start_and_end_handlers.png]]
#### Player and PlayerBehavior
[[https://github.com/r08521610/icg2020/blob/wiki/images/images/final_project/UML/player__player_behavior.png]]