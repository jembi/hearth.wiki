## Report Summary

[View the full report here](https://docs.google.com/document/d/1nmD8I6exos8asv0IdR9cQyEIhNU8A_je9e7DfOuAjFY?usp=sharing)

NB: This was an initial baseline report for Hearth to have some kind of an idea of how much Hearth is able to handle.

### Patient create stress test

In this test, hearth is put under stress, with **100 virtual** users making as many create Patient resources as possible during a **two minute** interval

|   | Cycle 1 | Cycle 2 | Cycle 3 | Average |
| - |-------- | ------- | ------- | ------- |
| Number of iterations (requests) | 44253 | 43318 | 43174 | **43581** |
| Request duration (Avg) (ms) | 189.75 | 204.55 | 199.46 | **197.92** |


### Patient-Encounter-Observations create test

In this test we create a **Patient, an Encounter and 2 Observations ** for that patient. The observations created are retrieved and creation of the resources are verified. The resources are created sequentially, with the test making **5 HTTP requests in each iteration for two minutes**

|   | Cycle 1 | Cycle 2 | Average |
| - |-------- | ------- | ------- |
| Number of iterations (requests) | 7309 | 7144 | **7226** |
| Iteration duration (seconds) | 1.22 | 1.25 | **1.24** |
| Request duration (Avg) (ms) | 243.68 | 249.63 | **246.66** |


### Patient-Encounter-Observations bundle create test

In this test the resources are created and fetched in a bundle request. The **5 resources consist of a Patient, Encounter, 2 Observations and fetch Observations query**, which is executed under a **two minute interval**

|   | Cycle 1 | Cycle 2 | Average |
| - |-------- | ------- | ------- |
| Number of iterations (requests) | 7518 | 7482 | **7500** |
| Iteration duration (seconds) | 1.18 | 1.19 | **1.19** |
| Request duration (Avg) (ms) | 1180 | 1190 | **1185** |


