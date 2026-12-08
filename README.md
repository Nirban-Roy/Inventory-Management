<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:134e5e,100:71b280&height=180&section=header&text=Inventory%20Management%20System&fontColor=ffffff&fontSize=42&fontAlignY=35&desc=A%20console%20app%20written%20in%20C&descAlignY=58" alt="Inventory Management System" />

![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)

**[🚀 Live website](https://nirban-roy.github.io/Inventory-Management/)**

</div>

A simple menu-driven program to manage product stock.

## ✨ Features

| | |
|---|---|
| ➕ **Add** | Up to 100 products |
| ✏️ **Update** | Change product details |
| 🗑️ **Delete** | Remove a product |
| 📋 **Display** | ID, name, quantity and price |

## 🔄 How it works

```mermaid
flowchart LR
    A(["Menu choice"]):::input --> B["Add, update, delete"]:::process
    B <--> C[("Array in memory")]:::data
    C --> D[/"Display"/]:::output
    classDef input fill:#1D4ED8,stroke:#0B2A6F,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef process fill:#6D28D9,stroke:#3B0F7A,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef data fill:#047857,stroke:#023D2C,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef output fill:#B45309,stroke:#5C2A04,color:#FFFFFF,stroke-width:2px,font-weight:bold
```

## ▶️ Run it

```bash
gcc main.c -o inventory
./inventory
```

## 🗂️ Directory structure

```text
Inventory-Management/
├── index.html
└── main.c
```

<div align="center">

Made by **[Nirban Roy](http://www.nirbanroy.com)**

</div>
