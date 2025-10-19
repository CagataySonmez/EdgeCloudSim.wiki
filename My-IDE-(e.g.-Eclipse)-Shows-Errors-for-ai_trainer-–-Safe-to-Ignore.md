## Overview

When importing the EdgeCloudSim project into your IDE (e.g., Eclipse), you may see the following error:

`JSONObject cannot be resolved to a type`

This occurs because the `ai_trainer` folder uses the **`json-simple-1.1.1.jar`** library for JSON processing. The folder is an **auxiliary directory** used for AI training tasks and **does not need to be included in the main project source**. The error is **safe to ignore** if you do not plan to run AI training.

The folder is part of the example application (`sample_app5`) and is **not directly part of the main simulation source code**.

## Why Errors Occur
- IDEs treat all `*.java` files as part of the source folder during import.
- Files such as `WekaModelCreator.java` are only meant for AI training purposes.
- Errors or warnings appear because the IDE expects them to be part of the main project.

## Recommended Usage
1. **If you do not plan to use AI training:**
   - Remove `ai_trainer` folder from the sources (Properties -> Java Build Path -> Source).
   - Ignore any errors related to `WekaModelCreator.java` or `JSONObject`.

2. **If you plan to use AI training:**
   - Add `ai_trainer` as a **separate Java Project** in your IDE.
   - Ensure the library **`json-simple-1.1.1.jar`** is added to the project build path.

## Summary
- `ai_trainer` is a **helper folder**, not required in the main source.  
- IDE import errors like `JSONObject cannot be resolved to a type` are **normal** and **do not prevent project execution**.  