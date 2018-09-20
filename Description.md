# Description
### Class Simple Description

# GameManager
> SceneManager - player
> UI Manager
> Tool Make Manual

SceneManager
Instance - Mem - File
LoadGeometryUpdateCorutine();
SaveGeometryUpdateCorutine();
GeomeTryUpdateCorutine();
CreateTempMap() : PerlinNoise used
Addblock, delBlock

Block structure
public bool isRender;
public int blockType;
public GameObject gameObject;

BlockMeshColorChange
If hit block, change block color

BlockPool block Gameobject pool

BlockPrefab
public GameObject m_geoPrefab;
    public int m_geoCode = 0;
    public int m_hp = 0;
    public bool m_hpReset = true;
    public AudioClip hitSoundClip;
    public bool m_canSetupBlock = true; //is block can setup
    public bool m_canDig = true;    //can dig
    public int m_blockDamage = 1;   //dmg to block
    public float m_blockDigDistance = 1.5f;   //dmg to block
    public bool m_canAttack = true; //can dmg to unit
    public int m_unitDamage = 1;    //dmg to unit
--

InputManager
change 3인칭 1인칭
inventory open/close
key input

ToolMakeManual
기존 조합식에 따른 item gen

ItemPool
small item pool


[PlayerInventory]
mainInventory  - slots... -  ImageUIEvent, InventoryEntry - itemText
fastInventory
toolInventory
madenInventory
slot :

shadow bug로 project move뒤 해결. 원인 못찾음.
FSM

not good
code 분리, 설계 부족, game engine loop 내부이해 x(collsion, batching, shader, static-dynamic..., graphics 전반적인 이해 부족)
