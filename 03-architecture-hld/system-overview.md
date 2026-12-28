```mermaid
---
title: "Vesta — High-Level Architecture"
---
flowchart LR
    subgraph UI["Channels & UI"]
        guest("Guest Web App")
        admin("Admin Portal")
        ai("AI Bots & Agents<br/>(Future)")
    end

    gateway("API Gateway<br/>(Auth & Routing)")

    subgraph Services["Core Services"]
        catalog("Experiences & Catalog<br/>Service")
        booking("Booking Service")
        offers("Offers & Credits<br/>Service")
        notify("Notification Service")
    end

    db[("Multi-Tenant<br/>Database")]

    guest --> gateway
    admin --> gateway
    ai --> gateway

    gateway --> catalog
    gateway --> booking
    gateway --> offers
    gateway --> notify

    catalog --> db
    booking --> db
    offers --> db
    notify --> db

    classDef client fill:#d6e6f5,stroke:#4a5568,stroke-width:1.5px,color:#1f2937
    classDef future fill:#fdebd3,stroke:#4a5568,stroke-width:1.5px,stroke-dasharray:6 4,color:#1f2937
    classDef gatewayStyle fill:#fff2cc,stroke:#4a5568,stroke-width:1.5px,color:#1f2937
    classDef service fill:#daf2e3,stroke:#4a5568,stroke-width:1.5px,color:#1f2937
    classDef storage fill:#eadcf2,stroke:#4a5568,stroke-width:1.5px,color:#1f2937

    class guest,admin client
    class ai future
    class gateway gatewayStyle
    class catalog,booking,offers,notify service
    class db storage
    style UI fill:none,stroke:#94a3b8,stroke-width:1.5px,stroke-dasharray:6 4
    style Services fill:none,stroke:#94a3b8,stroke-width:1.5px,stroke-dasharray:6 4
```
