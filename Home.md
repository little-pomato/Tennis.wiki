# Reference
https://swing.vision/

https://www.youtube.com/watch?v=L23oIHZE14w



```mermaid
flowchart LR
  subgraph Framework
    A1[Pipe] --> A2[Image From Pipe]
    A3[Video File] --> A4[Image From File]
    A2 --> B1[Field Detector]
    A2 --> B2[Player Detector]
    A2 --> B3[Ball Detector]
    A4 -.-> B1
    A4 -.-> B2
    A4 -.-> B3
    B1 --> C[Perspective Transform]
    B2 --> C
    B3 --> C
    C -->|processed coordinates| D1[Output To Pipe]
    C -->|processed coordinates| D2[Output To File]
    C -->|processed coordinates| E[Decision Module]
    E -->|fault / score / ...| D1
    E -->|fault / score / ...| D2
  end

  D1 --> F1[Pipe] --> G1[Schematic Display]
  D2 --> G2[Data File]
