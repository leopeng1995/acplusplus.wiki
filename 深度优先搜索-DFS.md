## 深度优先搜索 DFS

#### 拓扑排序 Topological Sorting

算法1，基于DFS+辅助栈：

使用一个辅助栈（空间复杂度O(n)），一个顶点只有当它所有的邻接点入栈以后，它才会被入栈。详见代码。

Topological Sorting is mainly used for _scheduling jobs from the given dependencies among jobs_. In computer science, applications of this type arise in _instruction scheduling_, _ordering of formula cell evaluation when recomputing formula values in spreadsheets_, _logic synthesis_, _determining the order of compilation tasks to perform in makefiles_, _data serialization_, and _resolving symbol dependencies in linkers_.