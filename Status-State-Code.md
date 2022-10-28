| State ID | Name                         | Short |                 Detail                 |
| :------: | :--------------------------- | :---: | :------------------------------------: |
|    0     | Waiting                      |   -   |         Sending data to judger         |
|    1     | Compiling                    |   -   |                   -                    |
|    2     | Judging                      |   -   |                   -                    |
|    3     | Waiting                      |   -   |     Judger uploading judge result      |
|    10    | Answer Correct               |  AC   |                   -                    |
|    11    | Partly Correct               |  PC   |       For contests in ACM format       |
|    12    | Time Limit Exceed            |  TLE  |                   -                    |
|    13    | Memory Limit Exceed          |  MLE  |                   -                    |
|    14    | Runtime Error                |  RE   |                   -                    |
|    15    | Wrong Answer                 |  WA   |                   -                    |
|    16    | Unknown Error                |  UKE  |                   -                    |
|    17    | Compile Error                |  CE   |                   -                    |
|    18    | Output Limit Exceed          |  OLE  |                   -                    |
|    20    | System Error                 |  SE   |       Error in judger / backend        |
|    21    | File Error                   |  FE   |              No test data              |
|    22    | Judger Configuration Error   |   -   |    Judger not configured correctly     |
|    23    | Judger Resource Limit Exceed |   -   | Judger ran out of memory / disk space  |
|    24    | Unsupported Language         |   -   | Code submitted in unsupported language |