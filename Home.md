## Arguments
1. reducer Function 接收state，action作为其参数，根据action返回新的state
2. preloadedState any 初始state,赋值给currentState
3. enhancer Function 增强器，增强/扩展createStore的功能

## Private Properties
1. currentReducer Function 当前reducer
2. currentState any 当前state
3. currentListeners Array 监听函数的数组（通过subscribe绑定）

## Returns
Store Object 保存了应用所有 state 的对象。改变 state 的惟一方法是 dispatch action。包含函数：
- getState:  获取currentState
- subscribe: 绑定监听函数，push进currentListeners
- dispatch:  action触发函数，调用reducer和监听函数


## redux
- createStore
- applyMiddleware
- compose
## react-redux
- Provider
- Connect
## redux-thunk
- thunk
