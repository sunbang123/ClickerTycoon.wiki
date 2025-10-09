> 작성자: 김선영


https://github.com/user-attachments/assets/c52979ab-fefd-4f16-998c-b7165777cd00


#### UI 구현요소

- UI 애니메이션 (바다, 나무)
- 플레이어와 보스 몬스터 Slider 스타일개선

* * *

##### 로직 구현

<img width="262" height="127" alt="image" src="https://github.com/user-attachments/assets/5a514ec6-caca-41bc-b290-6f475838195f" />

- 게임 데이터는 enum 자료형 구조를 사용.
- 플레이어 데이터는 게임 오브젝트에 부착하지 않고 new PlayerData(); new 연산자를 통해 생성.
- DontDestroyOnLoad로 데이터 매니저를 두고 플레이어 데이터를 관리.
- 승리할때마다 플레이어의 레벨이 1 오르고 인게임 Wave의 단계도 1 오른다.

<details>

```
public enum GameData // 게임 데이터 자료형
{
    Player_Level,
    Wave_Level,
    Gold,
}

public class PlayerData
{
    public Dictionary<GameData, int> battleData = new Dictionary<GameData, int>()
    {
        { GameData.Player_Level, 1 },
        { GameData.Wave_Level, 1 },
        { GameData.Gold, 1000 },
    };
      ...
}

public class DataManager : MonoBehaviour
{
    public static DataManager instance;
    public PlayerData playerData;

    private void Awake()
    {
        if (instance == null)
        {
            instance = this;
            DontDestroyOnLoad(gameObject);

            // new로 생성! 게임 오브젝트에 부착되는 클래스가 아니라서.
            playerData = new PlayerData();
        }
           ...
    }
}

...
// 인게임에서 설정방법
    // 데이터 가져오기
    private void Awake()
    {
        _waveNum = DataManager.instance.playerData.GetData(GameData.Wave_Level);
        _playerLv = DataManager.instance.playerData.GetData(GameData.Player_Level);
    }

    void Start()
    {
        t_wave.text = $"Wave {_waveNum}";
        instance = this;
    }
    // 데이터 갱신
    public void NextWave()
    {
        DataManager.instance.playerData.SetData(GameData.Wave_Level, ++_waveNum);
    }
    public void LevelUp()
    {
        DataManager.instance.playerData.SetData(GameData.Player_Level, ++_playerLv);
        Debug.Log($"Player Level Up! New Level: {_playerLv}");
    }
```

</details>

# 미구현된 계획

- 몬스터 사냥횟수 / 플레이어 사망횟수당 성의 마나와 보스몬스터의 궁극기 게이지가 참.
- 병사 추가(ex. 궁수, 마법사)
- 전투 승리 데이터 저장, 다음 웨이브는 2단계 보스가 나오도록 구현