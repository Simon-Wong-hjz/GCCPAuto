```mermaid
flowchart TB

%% ========== Styles / Legend ==========
classDef manual fill:#ffffff,stroke:#333,stroke-width:1px;
classDef auto fill:#eaeaea,stroke:#333,stroke-width:1px;
classDef decision fill:#fff,stroke:#333,stroke-width:1px;

subgraph LEGEND[图例]
direction TB
L1((人工)):::manual
L2((自动化)):::auto
end

%% ========== Exception handling (top) ==========
EH[异常处理]:::auto

%% ========== Main container: Machine Vision ==========
subgraph MV[自动化（主流程）]
direction TB

%% Entry / page readiness
MV0((开始)):::auto
MV1{判断界面是否\n加载/可用？}:::decision
MV2[页面错误]:::auto
MV3[分部分项页面]:::auto

MV0 --> MV1
MV1 -- 否 --> MV2 --> EH
MV1 -- 是 --> MV3

%% Section navigation / iterate “分部”
subgraph SEC[步骤1：分部遍历（白底框）]
direction LR

S1[展开分部]:::auto
S2{分部未展开？}:::decision
S3[回到首个含清单分部]:::auto
S4[选中首个分部]:::manual
S5[表格区域滚动至底部 ctrl+end]:::auto
S6{是否最后分部？}:::decision
S7[点击下一分部]:::manual
S8{是否有子分部？}:::decision
S9[自动化：提取分部名称]:::auto
S10[根据编号统计当前\n分部清单数]:::auto

S1 --> S2
S2 -- 是 --> S3 --> S4 --> S5 --> S10 --> S8
S2 -- 否 --> S10 --> S8
S8 -- 是 --> S9 --> S6
S8 -- 否 --> S6
S6 -- 否 --> S7 --> S1
end

MV3 --> S1

%% List iteration / extract list info
subgraph LIST[步骤2：清单处理（白底框）]
direction TB

C1[选中首个清单]:::manual
C2[提取清单编码、名称、\n项目特征]:::auto
C3[双击清单编码]:::manual
C4[提取清单指引表格]:::auto
C5[双击匹配的定额]:::manual
C6[等待3s]:::auto
C7[ESC * 5 间隔0.5s]:::auto
C8[关闭查询界面]:::manual
C9{是否完成当前分部\n所有清单？}:::decision
C10[选中下一清单]:::manual

C1 --> C2 --> C3 --> C4
end

%% Matching logic (AI workflow + confidence)
subgraph AIWF[AI工作流（底部左框）]
direction TB
A1[根据名称+项目特征，\n从清单指引表格中找到\n匹配度最高的一项或多项定额，\n并返回置信度]:::auto
A2{是否无结果 &\n是否存在重复定额？}:::decision
A3[抛弃本清单]:::auto
end

%% Coloring / decision after matching
subgraph COLOR[步骤3：标记与收尾（白底框）]
direction LR
K1{置信度是否低于90% &\n清单是否被抛弃？}:::decision
K2[点击颜色]:::manual
K3[标为红色]:::auto
K4[标为绿色]:::auto
end

%% Completion / notify
N1{是否完成所有分部？}:::decision
N2[通知完成]:::auto

%% Wire up LIST -> AIWF -> COLOR -> back
C4 --> A1 --> A2
A2 -- 是 --> A3 --> K1
A2 -- 否 --> K1

K1 --> K2
K1 -- 是 --> K3
K1 -- 否 --> K4

%% Return to list iteration
K3 --> C10
K4 --> C10
C10 --> C2

%% End of a section: move to next section or finish
C9 -- 否 --> C10
C9 -- 是 --> S6

%% After section iteration ends
S6 -- 是 --> N1
N1 -- 是 --> N2
N1 -- 否 --> S7

%% UI close sequence after matching (as in the diagram's right side)
A1 --> C5 --> C6 --> C7 --> C8 --> C9

end

%% Exception handling hook from within MV
MV2 -.-> EH

```