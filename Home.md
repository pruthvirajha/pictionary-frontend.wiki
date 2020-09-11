Welcome to the pictionary-frontend wiki!

**<u>Handoff Document</u>**

**10 Sep, 2020**
1. React strict mode is what causing the lifecycle methods to be executed twice.(Example: constructor, componentDidMount, etc)
2. This would happen only in development mode.
3. It is a good practice to keep methods as idempotent in lifecycle methods. 
4. It would be better to maintain a state in this case for socket connect like (NOT_CONNECTED, CONNECTING, CONNECTED)
5. Value of socket connection status can be seen before making actual connection call. 

Required learning
1. It would be better if we have the knowledge of react states before implementing this.

[Reference Link](https://reactjs.org/docs/strict-mode.html#detecting-unexpected-side-effects)