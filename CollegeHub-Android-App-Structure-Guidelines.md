# About
This wiki serves as a guideline to highlight naming conventions and folder structure that is recommended to follow to main consistency and quality of 
production.

## Naming Conventions

### Java Code (e.g Models, Utils etc.)
| Type      | Example          | Convention |
|-----------|------------------|------------|
| Variable  | `instructorName` | Camel Case |
| Constant  | `MAX_COURSES`    | Upper Case |
| Method    | `getCourses`     | Camel Case |
| Parameter | `allCourses`     | Camel Case |

### Android Classes (e.g Activities, Adapters, Fragments etc.)
| Type     | Example          | Convention |
|----------|------------------|------------|
| Activity | `MainActivity`   | Camel Case |
| Fragment | `CourseFragment` | Camel Case |
| Service  | `GradeService`   | Camel Case |

## Folder Structure
| Directory                           | File Type  |
|-------------------------------------|------------|
| `com.compsci.collegehub.activities` | Activities |
| `com.compsci.collegehub.models`     | Models     |
| `com.compsci.collegehub.utils`      | Utilities  |