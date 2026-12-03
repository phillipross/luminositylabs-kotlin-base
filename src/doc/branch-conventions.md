# Branch Conventions

| Branch / Tag                                    | Project Version   | Parent Version         | JavaJvmTarget | Kotlin | http4k   | jackson2 | Notes/Theme                              |
|-------------------------------------------------|-------------------|------------------------|---------------|--------|----------|----------|------------------------------------------|
| luminositylabs-kotlin-base/release/0.6.x        | v0.6.0.0-SNAPSHOT | parent v0.8.0-SNAPSHOT | 27            | v2.5.x | 6.52.x.x | 2.22.x + | latest java/kotlin                       |
| luminositylabs-kotlin-base/release/0.5.x (main) | v0.5.0.0-SNAPSHOT | parent v0.7.0-SNAPSHOT | 26            | v2.5.x | 6.61.x.x | 2.23.0   | pinned to java26, latest kotlin (2.5.x)  |
| luminositylabs-kotlin-base/release/0.4.2.x      | v0.4.2.0-SNAPSHOT | parent v0.6.1-SNAPSHOT | 25            | v2.5.x | 6.52.x.x | 2.22.x + | pinned to java25, latest kotlin (2.5.x)  |
| luminositylabs-kotlin-base/release/0.4.1.x      | v0.4.1.0-SNAPSHOT | parent v0.6.1-SNAPSHOT | 25            | v2.4.x | 6.52.x.x | 2.22.x + | pinned to java25, pinned to kotlin 2.4.x |
| luminositylabs-kotlin-base/release/0.4.0.x      | v0.4.0.0-SNAPSHOT | parent v0.6.1-SNAPSHOT | 25            | v2.3.x | 6.24.1.0 | 2.21.x + | pinned to java25, pinned to kotlin 2.3.x |
| luminositylabs-kotlin-base/release/0.3.2.x      | v0.3.2-SNAPSHOT   | parent v0.5.3-SNAPSHOT | 21            | v2.2.x | 6.52.0.0 | 2.21.x + | pinned to java21, pinned to kotlin 2.2.x |
| luminositylabs-kotlin-base/release/0.3.1.x      | v0.3.1.1-SNAPSHOT | parent v0.5.3-SNAPSHOT | 21            | v2.1.x | 6.24.1.0 | 2.21.x + | pinned to java21, pinned to kotlin 2.1.x | ima-0.6.x as of 20260606
| luminositylabs-kotlin-base/release/0.2.x        | v0.2.1-SNAPSHOT   | parent v0.5.3-SNAPSHOT | 21            | v1.9.x | 6.2.0.0  | 2.20.x   | pinned to java21, pinned to kotlin 1.x   |  
| luminositylabs-kotlin-base/release/0.1.5.x      | v0.1.5.0-SNAPSHOT | parent v0.4.4-SNAPSHOT | 17            | v2.5.x | 5.x      | 2.21.x + | pinned to java17, latest kotlin (2.5.x)  |
| luminositylabs-kotlin-base/release/0.1.4.x      | v0.1.4.1-SNAPSHOT | parent v0.4.4-SNAPSHOT | 17            | v2.4.x | 5.x      | 2.21.x + | pinned to java17, pinned to kotlin 2.4.x | ima-0.5.x as of 20260606
| luminositylabs-kotlin-base/release/0.1.3.x      | v0.1.3.0-SNAPSHOT | parent v0.4.4-SNAPSHOT | 17            | v2.3.x | 5.x      | 2.21.x + | pinned to java17, pinned to kotlin 2.3.x | ima-0.5.x as of 20260606
| luminositylabs-kotlin-base/release/0.1.2.x      | v0.1.2.1-SNAPSHOT | parent v0.4.4-SNAPSHOT | 17            | v2.2.x | 5.x      | 2.21.x + | pinned to java17, pinned to kotlin 2.2.x | ima-0.5.x as of 20260606                    
| luminositylabs-kotlin-base/release/0.1.1.x      | v0.1.1.0-SNAPSHOT | parent v0.4.4-SNAPSHOT | 17            | v1.9.x | 5.47.0.0 | 2.20.x   | pinned to java17, pinned to kotlin 1.x   |

releases 0.4.x is pinned at Java25
releases 0.2.x/0.3.x is pinned at Java21
releases 0.1.x is pinned at Java17
http4k v6.2.x is the highest version that can be used with kotlin 1.9.25
