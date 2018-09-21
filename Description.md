# Description
### Class Simple Description
***

### GameManager (Empty singleton)
> #### SceneManager
>> ##### Load and save geometry
>> ##### Has Player instance
>> ##### CreateMap with PerlinNoise
>> ##### Instance <-> mem <-> file
>> ##### Add & delete block logic
> #### UI Manager
>> ##### Has Inventory and cursor inventory slot
> #### Tool Make Manual
>> ##### crafting manual
***
######
### Block structure
> ###### bool isRender for sky
> ###### int blockType code
> ###### GameObject bindedGameObject
>> ###### Block info is in block prefab
***
######
### BlockMeshColorChange
> ###### If hit block, change block color temporary
***
######
### BlockPool block Gameobject pool
***
######
### BlockPrefab
> ###### public GameObject m_geoPrefab; // cur prefab
> ###### public int m_geoCode = 0; // 블록타입코드
> ###### public int m_hp = 0;  // block destroyed if hp == 0
> ###### public bool m_hpReset = true;
> ###### public AudioClip hitSoundClip;
> ###### public bool m_canSetupBlock = true; //is block can setup
> ###### public bool m_canDig = true;    //can dig
> ###### public int m_blockDamage = 1;   //dmg to block
> ###### public float m_blockDigDistance = 1.5f;   //dmg to block
> ###### public bool m_canAttack = true; //can dmg to unit
> ###### public int m_unitDamage = 1;    //dmg to unit
######
***
### InputManager
> ###### Get key input
>> ###### Change camera (1인칭 / 3인칭) with 'P' Key
>> ###### 1인칭 시점시 캐릭터 render off
>> ###### inventory open/close with 'I' Key
>> ###### jump with 'Space' Key
>> ###### slide with 'F' Key
######
*** 
### ToolMakeManual
> ###### 조합식 저장
> ###### Dictionary<GenItemCode(int), ToolMakeEntryListWithItemCode(class)>
> ###### class ToolMakeEntryListWithItemCode = { ToolMakeEntry(list), GenItemCode(int) }
> ###### class ToolMakeEntry = { block index(int), itemCode(int), needItemNum(int) }
######
***
#### ItemPool & BlockPool
> ###### Object instantiate cost를 줄이기 위한 Object pool
######
***
### PlayerInventory
> ###### Inventory 일반구성
>> ###### * Canvas
>> ###### ** Inventory Group GameObject
>> ###### *** Slots(ImageUIEvent)
>> ###### *** InventoryEntry
>> ###### **** ItemText

>> ###### main(메인 인벤토리), fast(하단), tool(조합란), madenInventory(완성란)으로 구성.
######