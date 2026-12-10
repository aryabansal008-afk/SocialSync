

<div align="center">

# SocialSync

### Social Network Analysis & Recommendation System

**Discover connections. Understand interests. Turn raw social data into meaningful recommendations.**

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![JSON](https://img.shields.io/badge/JSON-292929?style=for-the-badge&logo=json&logoColor=white)](https://www.json.org/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/aryabansal008-afk/SocialSync)

[Overview](#overview) · [Features](#key-features) · [Architecture](#system-workflow) · [Algorithms](#recommendation-logic) · [Getting Started](#getting-started)

</div>

---

## Overview

**SocialSync** is a Python-based social network analytics and recommendation system that explores the underlying recommendation mechanisms behind modern social networking platforms.

It models users, friendships and page interactions using structured JSON datasets, then applies graph-based traversal and shared-interest scoring to identify potential connections and recommend relevant content.

The project implements transparent, rule-based recommendation algorithms from scratch using Python's built-in data structures, without relying on external machine learning frameworks.

## Key Features

| Module | Functionality |
| :--- | :--- |
| **Data Ingestion** | Load structured user profiles, friendship IDs and page interactions from JSON. |
| **Data Preprocessing** | Remove invalid profiles, inactive users, repeated friendship entries and duplicate pages. |
| **Network Exploration** | Explore user profiles, existing connections, liked pages and the page catalog. |
| **People You May Know** | Discover friends-of-friends and rank candidates by mutual connections. |
| **Pages You Might Like** | Recommend unseen pages using shared-interest similarity. |
| **Collaborative Filtering** | Implement user-based recommendation logic using implicit feedback. |
| **Notebook-Based Analysis** | Explore individual operations through executable Jupyter notebooks. |

## Tech Stack

| Technology | Purpose |
| :--- | :--- |
| Python 3 | Core algorithms, data processing and recommendation logic |
| Jupyter Notebook | Interactive development and experimentation |
| JSON | Structured social network data storage |
| Dictionaries & Sets | ID-based lookups, deduplication and similarity computation |
| Graph Algorithms | Adjacency representation and neighborhood exploration |
| Collaborative Filtering | Personalized page recommendations |

## System Workflow

```mermaid
flowchart TD
    A[Raw Social Dataset] --> B[Data Preprocessing]
    B --> C[Cleaned JSON Output]
    D[Reference Social Dataset] --> E[User and Page Exploration]
    D --> F[Friendship Adjacency Map]
    D --> G[User-Page Interaction Map]
    F --> H[Mutual Connection Scoring]
    G --> I[Shared Interest Scoring]
    H --> J[Ranked Friend Recommendations]
    I --> K[Ranked Page Recommendations]
```

The preprocessing and recommendation notebooks currently operate as independent workflows. Recommendation algorithms use the reference dataset.

## Recommendation Logic

### 01. Graph-Based Friend Recommendation

The `people_you_may_know()` algorithm models friendship relationships as an adjacency map, where each user is represented as a node and friendships represent edges.

The algorithm follows five primary steps:

1. Retrieve the selected user's direct friends.
2. Traverse the friends of each direct friend.
3. Exclude the selected user and existing connections.
4. Calculate mutual-friend scores for potential connections.
5. Rank recommendations in descending order of their scores.

#### Mathematical Representation

For reciprocal friendships, the mutual connection score is:

$$
S(u,v) = |N(u) \cap N(v)|
$$

Where:

- `u` represents the target user.
- `v` represents a potential connection.
- `N(u)` represents the neighborhood of user `u`.
- `S(u,v)` represents the mutual connection score.

#### Example

```mermaid
graph LR
    A[Amit] --- B[Priya]
    A --- C[Rahul]
    B --- D[Sara]
    A -. Recommended Connection .- D
```

```text
Input:
user_id = 1

Output:
[4]
```

Sara is recommended to Amit because they share Priya as a mutual connection.

### 02. Shared-Interest Page Recommendation

The `pages_you_might_like()` algorithm implements a user-based collaborative filtering approach using page interactions as implicit feedback.

The recommendation engine:

1. Builds a mapping between users and their liked pages.
2. Calculates shared interests between the target user and other users.
3. Identifies pages that the target user has not already liked.
4. Assigns recommendation scores based on shared interests.
5. Returns page IDs ranked by their accumulated scores.

#### Similarity Function

$$
Similarity(u,v) = |L(u) \cap L(v)|
$$

#### Recommendation Score

$$
Score(u,p) = \sum_{\substack{v \neq u \\ p \in L(v)}} Similarity(u,v)
$$

Where:

- `L(u)` represents pages liked by user `u`.
- `p` represents a candidate page.
- `Similarity(u,v)` represents the number of shared interests.

#### Example

```text
Input:
user_id = 3

Output:
[102, 104]
```

| Page ID | Recommended Page |
| :--- | :--- |
| 102 | Data Science Enthusiasts |
| 104 | Web Dev Hub |

The current implementation includes unseen pages with zero similarity scores. A positive-score filtering threshold is planned as a future improvement.

## Data Preprocessing

SocialSync includes a dedicated preprocessing pipeline to transform inconsistent social network data into a structured and more reliable dataset.

| Operation | Description |
| :--- | :--- |
| Profile Validation | Removes profiles with empty names. |
| Friendship Deduplication | Eliminates repeated friendship IDs. |
| Inactive User Removal | Removes users without friendships or page interactions. |
| Page Deduplication | Eliminates duplicate page records based on unique IDs. |
| JSON Serialization | Exports the processed dataset for subsequent use. |

```mermaid
flowchart LR
    A[Raw JSON] --> B[Profile Validation]
    B --> C[Deduplication]
    C --> D[Inactive User Removal]
    D --> E[Cleaned JSON]
```

## Dataset Structure

The social network dataset consists of two primary collections: `users` and `pages`.

```json
{
  "users": [
    {
      "id": 1,
      "name": "Amit",
      "friends": [2, 3],
      "liked_pages": [101]
    }
  ],
  "pages": [
    {
      "id": 101,
      "name": "Python Developers"
    }
  ]
}
```

Friendships and page interactions are represented through unique numeric identifiers, enabling efficient relationship mapping and interest-based comparisons.

## Repository Structure

```text
SocialSync/
│
├── README.md
│
├── codebook_data.json
│   └── Reference social network dataset
│
├── unordered_data.json
│   └── Raw dataset containing inconsistencies
│
├── unorder_cleaning.json
│   └── Processed and cleaned dataset
│
├── display_people.ipynb
│   └── Social network exploration
│
├── unorder_cleaning.ipynb
│   └── Data preprocessing and cleaning
│
├── mutual_friends.ipynb
│   └── Graph-based friend recommendation
│
└── recommended_pages.ipynb
    └── Collaborative filtering implementation
```

## Getting Started

### Prerequisites

- Python 3
- Jupyter Notebook
- Git

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/aryabansal008-afk/SocialSync.git
```

**2. Navigate to the project directory**

```bash
cd SocialSync
```

**3. Create a virtual environment**

```bash
python3 -m venv .venv
```

**4. Activate the virtual environment**

macOS / Linux:

```bash
source .venv/bin/activate
```

Windows:

```bash
.venv\Scripts\activate
```

**5. Install Jupyter Notebook**

```bash
python -m pip install notebook
```

**6. Launch Jupyter Notebook**

```bash
python -m notebook
```

Select an available Python 3 kernel and execute the notebooks from the repository directory.

## Explore the Notebooks

| Notebook | Description |
| :--- | :--- |
| [display_people.ipynb](display_people.ipynb) | Explore users, friendships and page interactions. |
| [unorder_cleaning.ipynb](unorder_cleaning.ipynb) | Perform data cleaning and preprocessing. |
| [mutual_friends.ipynb](mutual_friends.ipynb) | Generate graph-based friend recommendations. |
| [recommended_pages.ipynb](recommended_pages.ipynb) | Generate personalized page recommendations. |

No external APIs, databases or API keys are required.

## Core Concepts

SocialSync demonstrates the practical application of several computer science and data science fundamentals:

- Graph Theory
- Social Network Analysis
- Adjacency Maps
- Link Prediction
- Collaborative Filtering
- Implicit Feedback Systems
- Set Theory and Intersection
- Data Cleaning and Transformation
- Similarity-Based Ranking
- Recommendation System Design

## Potential Applications

The fundamental algorithms implemented in SocialSync can be extended to support:

- Social networking platforms
- Professional networking systems
- Community discovery platforms
- Content recommendation engines
- Interest-based matchmaking
- Customer personalization systems
- Social graph analytics

## Future Roadmap

SocialSync is currently a notebook-based recommendation system prototype. Future development will focus on improving recommendation quality, scalability and accessibility.

- [x] JSON-based data ingestion
- [x] Data cleaning and preprocessing
- [x] Social relationship mapping
- [x] Mutual-friend recommendation algorithm
- [x] Shared-interest recommendation algorithm
- [ ] Friendship reference validation
- [ ] Positive-score filtering and deterministic tie-breaking
- [ ] Jaccard similarity and cosine similarity
- [ ] Integrated data preprocessing pipeline
- [ ] Graph visualization using NetworkX
- [ ] Automated testing and validation
- [ ] Recommendation evaluation using Precision@K and Recall@K
- [ ] REST API integration using FastAPI
- [ ] Interactive analytics dashboard
- [ ] Database integration
- [ ] Scalable recommendation architecture

## Contributing

Contributions, suggestions and improvements are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Push your branch.
5. Open a pull request.

## Author

**Arya Bansal**

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/aryabansal008-afk)

---

<div align="center">

### SocialSync

**Exploring the algorithms behind meaningful social connections.**

If you find this project useful, consider giving the repository a ⭐.

</div>
