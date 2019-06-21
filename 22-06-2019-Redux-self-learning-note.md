Flux:
Views -> Actions -> Dispatcher -> Store

Redux:
* 整個 Redux app 的 state 存放在唯一的 Store
* Store 是由一個(含)以上的 Reducer，再加上 getState()、dispatch(action)、subscribe(listener) 組成，而多個 Reducer 的合併是藉由 combineReducer() 來達成
* 了解一個 Redux app 含有哪些 state，只需看有哪些 Reducers
* Redux 的 state 並非 React 裡的 state，只是剛好名稱相同，使用 Redux 時不會用到 React 的 state，Redux state 的更新是由 Store 內部 dispatch(action) 及 subscribe(listener) 實作
* state 是唯讀的，要改變 state 唯一的方法是藉由 store.dispatch(action)，發送 action 給 Reducer
* Reducer 接受兩個參數，previous state 以及要被 dispatch 的 action，並對其有興趣的 action 執行對應動作來更新 state (回傳新的 state)
* 跟 Flux 不一樣的是，Redux 沒有 Dispatcher 的概念。這是因為它依靠 pure function 而不是 event emitter，而且組合 pure function 很簡單而不需要額外的實體來管理它們。
* 另一個跟 Flux 重要的不同是 Redux 假設你永遠不會變動你的舊資料。
* Reducer 必須為 pure function (意指 1.相同的輸入永遠會得到相同的輸出 2.沒有副作用 3.不依賴外部變數)