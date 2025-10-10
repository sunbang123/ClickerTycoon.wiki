> 작성자: 김선영

https://github.com/user-attachments/assets/bc817aa9-4d25-4cc7-b002-71614bbf230c

- 원형 Collider를 두어 자신의 Collider 바깥쪽으로 Ray를 쏜다. Ray에 관통한 적을 공격!
- 자신의 Collider에 닿으면 Ray는 자신을 반환하기 때문에 바깥쪽에 쏜다. Ray에 닿은 물체를 전부 가져올수 있지만 비효율적이다.
- 테스트를 위해 사거리에 다가오면 즉시 넉백하도록 OnTriggerEnter를 사용했다.
- 추후 전투 시스템을 위해 OnTriggerStay로 전투상황을 지속 감지, 몬스터가 원거리 딜러에게 다가오도록 테스트 해볼 예정
- 빨간 Ray Line이 아군이 쏜 광선이고 초록색 Ray Line이 몬스터가 쏜 광선이다.

#### 핵심코드

```csharp
// 상대 방향 계산
Vector2 direction = (other.transform.position - transform.position).normalized;

// CircleCollider2D 기준으로 바깥 위치 계산
CircleCollider2D col = GetComponent<CircleCollider2D>();
float radius = col.radius * transform.localScale.x; // 스케일 반영
Vector2 center = (Vector2)transform.position + col.offset;
Vector2 startPoint = center + direction * radius;

// Raycast 거리 제한
float rayLength = 0.5f;

// 디버그 선 그리기
Debug.DrawRay(startPoint, direction * rayLength, Color.green, 1f);
        
int layerMask = LayerMask.GetMask("User");


// Raycast 발사
RaycastHit2D hit = Physics2D.Raycast(startPoint, direction, rayLength, layerMask);

if (hit.collider == null) return;

... // 전투 로직

```

#### UI 개선

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/19cbbd3c-c518-402f-81d1-2ca033043840" />

- 맵 사이에 장애물을 두었다! 탑 위에 보물상자를 배치했다.
- 상자 보상은 각각 다르게 작용하도록
- 전투 점수가 있는데 일정 점수에 도달하면 상자가 자동으로 열림. 일종의 이스터에그