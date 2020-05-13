* Joint Configurations
  * Trolley: X, Y, Z Motion 設定為 Limited，透過程式更改 LinearLimit.Limit 數值，使擺錘能更符合物理的擺動。

    [[https://github.com/r08521610/icg2020/blob/master/images/project02/TrolleyJointConfiguration.png]]
    
    * Hook

      [[https://github.com/r08521610/icg2020/blob/master/images/project02/HookJointConfiguration.png]]
    
      * Joint Body
     
        [[https://github.com/r08521610/icg2020/blob/master/images/project02/JointBodyJointConfiguration.png]]


* Operation Control
  * Jim, Trolley, Hook 層級設定為 Jim > Trolley > Hook
  * Jim：鍵盤 A、D 鍵控制 Jim 以下所有 GameObject 左右旋轉。

    [[https://github.com/r08521610/icg2020/blob/master/images/project02/JibEntity.png]]

  * Trolley：鍵盤 W、S 鍵控制 Trolley 以下所有 GameObject 前後移動。

    [[https://github.com/r08521610/icg2020/blob/master/images/project02/TrolleyEntity.png]]

  * Hook：鍵盤 E、Q 鍵控制 Trolley、Hook 間 Joint Linear Limit Limit 數值，使 Hook 根據重力做物理行為。

    [[https://github.com/r08521610/icg2020/blob/master/images/project02/HookEntity.png]]