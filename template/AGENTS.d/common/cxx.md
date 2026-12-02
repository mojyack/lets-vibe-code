C++ Coding Rules
- use `auto` variable type
```
std::array<int,4> bad;
auto good = std::array<int,4>();
```
- use trailing return type
```
int bad() {...}
auto good() -> int {...}
```
- utilize `ensure` `unwrap` macros from `cutil-macros`
```
// bad
if(!may_fail()) {
    printf("function failed");
    return false;
}
// good
ensure(may_fail(), "error");
// bad
auto may_null = get_ptr();
if(!may_null) {
    printf("null pointer");
    return false;
}
// good
unwrap(ptr, get_ptr(), "null pointer");
```
- put a trailing comma after the last enumerator of an enum
```
enum class Bad { a, b };
enum class Good { a, b, };
```
- source includes are relative to the including file (no include_directories)
- apply clang-format before committing
