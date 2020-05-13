* [[Physics Model & Operation Control]]
* [[Lifting Task]]
* Extra
  * 鏡頭加上簡單 Post Processing。
  * Collision notification
    * Hook 使用 Raycast 偵測底下一定範圍內是否有可拖動物件，若有該物件會呈現黃色；物件吊起時，則會呈現紅色。
    * 物件放於不同停放區會呈現不同顏色。
    * Pickable Entity：物件下只要加了 Pickable.cs 這隻程式表示該物件可被拖動，加入 MeshRenderer 便可根據不同狀態變色。HookEntity 偵測物件時會判斷 ```if (!hit.collider.GetComponent <Pickable> ()) return;```。
    
