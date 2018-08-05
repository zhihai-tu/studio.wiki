## @RequestMapping/@GetMapping/@PostMapping三者的区别

### Spring4.3中引进了｛@GetMapping、@PostMapping、@PutMapping、@DeleteMapping、@PatchMapping｝，来帮助简化常用的HTTP方法的映射，并更好地表达被注解方法的语义。

1. @RequestMapping如果没有指定请求方式，将接收Get,Post,Head,Options等所有的请求方式
2. @GetMapping是一个组合注解，是@RequestMapping(method = RequestMethod.GET)的缩写。
3. @PostMapping是一个组合注解，是@RequestMapping(method = RequestMethod.POST)的缩写。