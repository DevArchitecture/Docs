---
id: pagination
title: Sayfalama
---

Liste uç noktaları, her zamanki `IDataResult` içinde bir **`PaginatedResult<T>`** döndürür. Handler'lar
bunu `PageNumber` ve `PageSize` taşıyan `BasePaginatedQuery`'den üretir.

## Query

```csharp
public class GetUsersQuery : BasePaginatedQuery<UserDto>
{
    public GetUsersQuery(int pageNumber = 1, int pageSize = 10)
        : base(pageNumber, pageSize) { }
}
```

## Handler

```csharp
public async Task<IDataResult<PaginatedResult<IEnumerable<UserDto>>>> Handle(
    GetUsersQuery request, CancellationToken cancellationToken)
{
    var list = await _repository.GetListAsync();
    var total = list.Count;

    var paged = list
        .Skip((request.PageNumber - 1) * request.PageSize)
        .Take(request.PageSize)
        .Select(x => _mapper.Map<UserDto>(x))
        .ToList();

    var result = new PaginatedResult<IEnumerable<UserDto>>(paged, request.PageNumber, request.PageSize)
    {
        TotalRecords = total,
        TotalPages = (int)Math.Ceiling(total / (double)request.PageSize)
    };

    return new SuccessDataResult<PaginatedResult<IEnumerable<UserDto>>>(result);
}
```

## Controller

```csharp
[HttpGet]
public async Task<IActionResult> GetList([FromQuery] int pageNumber = 1, [FromQuery] int pageSize = 10)
{
    var result = await Mediator.Send(new GetUsersQuery(pageNumber, pageSize));
    return result.Success ? Ok(result.Data) : BadRequest(result.Message);
}
```

## Yanıt

```json
{
  "success": true,
  "message": "List was paginated successfully.",
  "data": [ ... ],
  "pageNumber": 1,
  "pageSize": 10,
  "totalPages": 5,
  "totalRecords": 42,
  "firstPage": "https://localhost:5101/api/v1/users?pageNumber=1&pageSize=10",
  "lastPage": "https://localhost:5101/api/v1/users?pageNumber=5&pageSize=10",
  "nextPage": "https://localhost:5101/api/v1/users?pageNumber=2&pageSize=10",
  "previousPage": null
}
```

## İstemci tarafı

JS istemcilerinde iki yardımcı vardır: `fetchAllRows` (Vue/React) ve `getAllRows` (Angular).
`PaginatedResult` gövdesini açarlar ve `nextPage` üzerinden sayfaları dolaşırlar; düz dizi döndüren uç
noktalar olduğu gibi geçer. Tam liste gereken ilişki diyaloglarında bunları, sayfalı tablolarda doğrudan
`pageNumber`/`pageSize` parametrelerini kullanın.
