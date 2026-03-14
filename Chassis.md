## Design board

[This Miro board](https://miro.com/app/board/uXjVG6N9M8w=/?share_link_id=54610004272) contains some of the topics concerning chassis development.

## Roadmap

The plan is to first create a base model of which we branch out all the variants of the chassis. The following flowchart illustrates that:

```mermaid
flowchart
    A[General 3D model<br/>based on PCB]

    A --> C[Optimize for 3D printing]
    C --> D[Slice]

    A --> E[Optimize for CNC Milling]
    E --> F[Technical Drawing]
    E --> G[Write CNC machining program]

%% Define Colors
    classDef untouched fill:#d1d1d1,stroke:#333,stroke-width:2px,color:#000;
    classDef doing fill:#ededbb,stroke:#333,stroke-width:2px,color:#000;
    classDef done fill:#baf5bb,stroke:#333,stroke-width:2px,color:#000;

%% Apply Classes
    class A,B doing;
    class C,D,E,F,G untouched;

```

✅ done 🟨 doing ⬜ untouched



## Designing Process

### CAD Software

We use Onshape as our CAD Program because it makes collaboration really easy.

### View Progress

To see where we're at you can access the [Public Project at Onshape.](https://cad.onshape.com/documents/4e52c2512b67af09635f94b3/w/56ef775ef64c6c9cfce93a1f/e/4e6df7991d5269c6c76f6984)

To view it you **need** an Onshape Account (but the free plan is enough).

### Contribute
[_coming soon..._]

Written by @MavLeague
Edited by @v_electronics