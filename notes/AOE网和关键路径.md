---
created_at: "2026-03-20"
updated_at: "2026-12-27"
tags:
    - 计算机基础
archived: true
---

[数据结构](./数据结构.md) / 6. 图 / 6.6 拓扑排序 / 6.6.2 AOE网和关键路径

# AOE网和关键路径

**AOE网**: 在一个表示工程的带权有向图中, 用顶点表示事件, 用有向边表示活动, 用边上的权值表示活动的持续时间, 这种用边表示活动的网称为 AOE 网(Activity On Edge Network). AOE 网通常只有一个入度为 0 的源点(起点)和一个出度为 0 的汇点(终点), 且不应有回路.

**etv (earliest time of vertex)**: 事件最早发生的时间, 按拓扑序从前往后推, 对所有前驱事件取 $\text{etv} + w$ 的最大值, 其中 $w$ 为对应活动的持续时间.

**ltv (latest time of vertex)**: 事件最晚发生的时间, 在不推迟整个工期的前提下按逆拓扑序从后往前推, 对所有后继事件取 $\text{ltv} - w$ 的最小值, 其中 $w$ 为对应活动的持续时间.

**关键活动**: 活动(弧 $u \to v$)的最早开始时间 $\text{etv}[u]$ 等于最迟开始时间 $\text{ltv}[v] - w(u, v)$ 的活动, 即满足 $\text{etv}[u] + w(u, v) = \text{ltv}[v]$ 的活动. 由关键活动构成的从源点到汇点的路径称为**关键路径**; 关键路径是源点到汇点路径长度最长的路径, 可能不唯一. 仅凭顶点满足 $\text{etv} = \text{ltv}$ 不能直接断定由这些顶点任意相连构成的路径都是关键路径.

```C
#include <stdio.h>
#include <stdlib.h>

typedef int VertexType;
typedef int EdgeType;

#define MAXSIZE 100
#define MAX 0x7fffffff

typedef struct{
    VertexType vertex[MAXSIZE];
    EdgeType arc[MAXSIZE][MAXSIZE];
    int vertex_num;
    int edge_num;
}Mat_Graph;

typedef struct EdgeNode{
    int edge_vex;
    int weight;
    struct EdgeNode* next;
}EdgeNode;

typedef struct VertexNode{
    int in;
    VertexType data;
    EdgeNode* head;
}VertexNode;

typedef VertexNode Adj_List[MAXSIZE];

typedef struct{
    Adj_List adj_list;
    int vertex_num;
    int edge_num;
}Adj_Graph;

typedef Adj_Graph* Adj_List_Graph;

void create_graph(Mat_Graph* G){
    G->vertex_num = 10;
    G->edge_num = 13;

    for(int i = 0; i < G->vertex_num; i++){
        G->vertex[i] = i;
    }

    for(int i = 0; i < G->vertex_num; i++){
        for(int j = 0; j < G->vertex_num; j++){
            if(i == j){
                G->arc[i][j] = 0;
            }
            else{
                G->arc[i][j] = MAX;
            }
        }
    }

    G->arc[0][1] = 3;
    G->arc[0][2] = 4;
    G->arc[1][3] = 5;
    G->arc[1][4] = 6;
    G->arc[2][3] = 8;
    G->arc[2][5] = 7;
    G->arc[3][4] = 3;
    G->arc[4][6] = 9;
    G->arc[4][7] = 4;
    G->arc[5][7] = 6;
    G->arc[6][9] = 2;
    G->arc[7][8] = 5;
    G->arc[8][9] = 3;
}

void create_adj_graph(Mat_Graph G, Adj_List_Graph* ALG){
    EdgeNode* e;

    *ALG = (Adj_List_Graph)malloc(sizeof(Adj_Graph));
    (*ALG)->vertex_num = G.vertex_num;
    (*ALG)->edge_num = G.edge_num;

    for(int i = 0; i < G.vertex_num; i++){
        (*ALG)->adj_list[i].in = 0;
        (*ALG)->adj_list[i].data = G.vertex[i];
        (*ALG)->adj_list[i].head = NULL;
    }

    for(int i = 0; i < G.vertex_num; i++){
        for(int j = 0; j < G.vertex_num; j++){
            if(G.arc[i][j] != 0 && G.arc[i][j] < MAX){
                e = (EdgeNode*)malloc(sizeof(EdgeNode));
                e->edge_vex = j;
                e->weight = G.arc[i][j];
                e->next = (*ALG)->adj_list[i].head;
                (*ALG)->adj_list[i].head = e;
                (*ALG)->adj_list[j].in++;
            }
        }
    }
}

void critical_path(Adj_List_Graph ALG){
    EdgeNode* e;
    int top = -1;
    int top2 = -1;
    int stack[MAXSIZE];
    int stack2[MAXSIZE];
    int etv[MAXSIZE];
    int ltv[MAXSIZE];
    int curr;
    int k;
    int count = 0;
    for(int i = 0; i < ALG->vertex_num; i++){
        if(ALG->adj_list[i].in == 0){
            top++;
            stack[top] = i;
        }
    }

    for(int i = 0; i < ALG->vertex_num; i++){
        etv[i] = 0;
    }

    while(top != -1){
        curr = stack[top];
        top--;

        top2++;
        stack2[top2] = curr;
        count++;

        e = ALG->adj_list[curr].head;

        while(e != NULL){
            k = e->edge_vex;
            ALG->adj_list[k].in--;
            if(ALG->adj_list[k].in == 0){
                top++;
                stack[top] = k;
            }

            if(etv[curr] + e->weight > etv[k]){
                etv[k] = etv[curr] + e->weight;
            }
            e = e->next;
        }
    }

    if(count != ALG->vertex_num){
        printf("图中存在回路, 无法求关键路径\n");
        return;
    }

    printf("etv: ");
    for(int i = 0; i < ALG->vertex_num; i++){
        printf("%d -> ", etv[i]);
    }
    printf("End\n");

    int maxTime = 0;
    for(int i = 0; i < ALG->vertex_num; i++){
        if(etv[i] > maxTime){
            maxTime = etv[i];
        }
    }

    for(int i = 0; i < ALG->vertex_num; i++){
        ltv[i] = maxTime;
        if(ALG->adj_list[i].head == NULL){
            ltv[i] = etv[i];
        }
    }

    while(top2 != -1){
        curr = stack2[top2];
        top2--;

        e = ALG->adj_list[curr].head;
        while(e != NULL){
            k = e->edge_vex;
            if(ltv[k] - e->weight < ltv[curr]){
                ltv[curr] = ltv[k] - e->weight;
            }
            e = e->next;
        }
    }

    printf("ltv: ");
    for(int i = 0; i < ALG->vertex_num; i++){
        printf("%d -> ", ltv[i]);
    }
    printf("End\n");

    printf("critical vertices: ");
    for(int i = 0; i < ALG->vertex_num; i++){
        if(etv[i] == ltv[i]){
            printf("V%d ", i);
        }
    }
    printf("\n");

    printf("critical activities:\n");
    for(int i = 0; i < ALG->vertex_num; i++){
        e = ALG->adj_list[i].head;
        while(e != NULL){
            k = e->edge_vex;
            if(etv[i] + e->weight == ltv[k]){
                printf("V%d -> V%d, weight %d\n", i, k, e->weight);
            }
            e = e->next;
        }
    }
}

int main(){
    Mat_Graph G;
    Adj_List_Graph ALG;
    create_graph(&G);
    create_adj_graph(G, &ALG);
    critical_path(ALG);
    return 0;
}
```

## 相关笔记

- 上一篇: [AOV网](./AOV网.md)
- 下一篇: [顺序查找](./顺序查找.md)
- 返回索引: [数据结构](./数据结构.md)
