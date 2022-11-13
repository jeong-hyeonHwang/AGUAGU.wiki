## UIComponent Setting
|Before Game Start|After Game Start|After Game End|
|:---:|:---:|:---:|
|<img src="https://user-images.githubusercontent.com/96641477/201478958-ee488a10-5b55-45ed-8f26-2b60787e20d2.png"/>|<img src="https://user-images.githubusercontent.com/96641477/201478963-be80c750-8a18-4fa2-a313-35652ccd3c94.png"/>|<img src="https://user-images.githubusercontent.com/96641477/201478965-03de6a6c-544b-40bd-a194-010952d316b0.png"/>|

|Status|Property Name|PropertyType|Description|
|:---:|:---:|:-------:|:---|
|`Before Game Start`|**yellowFruitShapeLayer**|**CAShapeLayer**|Interactable Object를 그려주는 Layer 계층|
|`Before Game Start`|**yellowFruitShape**|**UIBezierPath**|Interactable Object의 모양을 그리는 Path|
|`Before Game Start`|**nameLabel**|**UILabel**|게임의 타이틀을 표시하는 Label|
|`Before Game Start`|**highScoreValueLabel**|**UILabel**|게임의 최고 기록을 표시하는 Label|
|`After Game Start`|**particleShapeLayer**|**CAShapeLayer**|Interactable Object를 먹은 경우 발생하는 Particle을 그려주는 Layer 계층|
|`After Game Start`|**particleShape**|**UIBezierPath**|Interactable Object를 먹은 경우 모양을 그리는 Path|
|`After Game End`|**highScoreNoticeLabel**|**UILabel**|게임 종료 후 최고 기록을 달성했는지를 알려주는 Label|
|`After Game End`|**scoreLabel**|**UILabel**|게임의 기록을 알려주는 Label|
|`After Game End`|**gameOverLabel**|**UILabel**|게임이 종료되었는지를 나타내는 Label|

---