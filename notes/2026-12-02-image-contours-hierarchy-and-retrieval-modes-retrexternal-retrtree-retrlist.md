# Image Contours: Hierarchy and Retrieval Modes (RETR_EXTERNAL, RETR_TREE, RETR_LIST)

### Core Concept
Contour hierarchy defines parent-child relationships between boundaries, distinguishing outer shapes from inner holes. Retrieval modes dictate which contours OpenCV detects and how their nesting structure is recorded.

### How It Works
`RETR_LIST` retrieves all contours flatly without establishing relationships. `RETR_EXTERNAL` extracts only extreme outer boundaries, ignoring nested children, while `RETR_TREE` reconstructs the complete, multi-level genealogical hierarchy of all nested shapes.

### Key Takeaway
- Use `RETR_EXTERNAL` for simple object counting and `RETR_TREE` when analyzing nested internal features or holes.