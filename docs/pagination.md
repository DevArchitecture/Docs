---
id: pagination
title: Pagination
---

List endpoints return a **`PaginatedResult<T>`** wrapped in the usual `IDataResult`. Handlers build it
from `BasePaginatedQuery`, which carries `PageNumber` and `PageSize`.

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

## Response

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

## Client side

JS clients keep two helpers: `fetchAllRows` (Vue/React) and `getAllRows` (Angular). They unwrap the
`PaginatedResult` body and loop `nextPage`; endpoints that still return a bare array are passed through
unchanged. Use them for relation dialogs where the full list is required, and `pageNumber`/`pageSize`
directly for paged tables.
