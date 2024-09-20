![image](https://github.com/user-attachments/assets/0b68d741-8500-496a-bc7f-b5b5632eb9a8)




![line](https://github.com/user-attachments/assets/6e833e4c-77f1-4689-aaac-7360decffe65)

These settings are responsible for framerate when the Actor/Character/Pawn is outside of the camera. 

![image](https://github.com/user-attachments/assets/ae7352da-6f14-457b-8698-6a1ef2ae144f)

* **MaxSignificanceOutsideScreen** - is the maximum TickRate you can have when your Actor/Character/Pawn is off screen. This value can be from 0 to 1!

* **DisableSignificanceOutsideScreenCheckNearlyDistanceSq** - This is an area where angle based Significance will not work! This is needed for example when you want SkeletalMesh animations to work smoothly when the AI is close to the player! **The distance is squared! For example, if I want to make the distance this 500 units, it should be 500 * 500 = 250 000**! The picture shows 1,000,000, which is 1,000 * 1,000!


![line](https://github.com/user-attachments/assets/6e833e4c-77f1-4689-aaac-7360decffe65)

SignificanceCurve - used to set tick rate depending on distance! The distance is square

![image](https://github.com/user-attachments/assets/b5f2309b-588a-46ee-9d40-911e60d4d1b1)


The optimal values are already set by default, but you can create your own Curve and customize a different curve for each Actor/Character/Pawn!

![image](https://github.com/user-attachments/assets/0297397e-fd42-4aa5-9ec0-978aa5d7ba3c)

