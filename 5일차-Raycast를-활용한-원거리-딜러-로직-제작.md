> 작성자: 김선영

https://github.com/user-attachments/assets/bc817aa9-4d25-4cc7-b002-71614bbf230c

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