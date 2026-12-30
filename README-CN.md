# wang-json-schema

0.2：有界 JSON Schema 子集与 RFC6901 指针，导入 JsonSchemaCodec，
精确依赖 WangJson 773cb30a（保留旧 tag）。先校验整棵 schema，即使属性
未出现也不跳过。支持 type、required（唯一字符串）、properties、items、
minimum/maximum（int64）、minLength/maxLength（Unicode 码点数）、
enum（非空、最多256项、结构相等且对象顺序不影响）。未知关键字、$ref、
布尔 schema、非本子集类型及错误边界全部明确失败，不发起网络访问。
ResolvePointer 使用原生已检查指针规则，严格 ~0/~1、规范数组索引及 null/缺失
区分。schema 最大64KiB，数据最大1MiB，深度及全局访问65536均有预算；
指针最多2048码点64段。不是完整 JSON Schema 方言或业务授权。
Mac 1975465 CWANG=0 主验证4/4，无新原生/跨平台声明。
