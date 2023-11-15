| Description | Method | URL                                         |
|:-----------:|:------:|:--------------------------------------------|
|    회원가입     |  POST  | /users                                      |
|     로그인     |  POST  | /users/login                                |
|   카테고리 목록   |  GET   | /categories                                 |
|    예산 설정    |  POST  | /categories/{categoryId}/budgets            |
|    예산 설계    |  POST  | /categories/{categoryId}/budgets/auto       |
|  추천 예산 설계   |  PUT   | /categories/{categoryId}/budgets/{budgetId} |
|    지출 기록    |  POST  | /expense                                    |
|  지출 목록 조회   |  GET   | /expense?search                             |
|  지출 조회 상세   |  GET   | /expense/{expenseId}                        |
|    지출 수정    |  PUT   | /expense/{expenseId}                        |
|    지출 삭제    | DELETE | /expense/{expenseId}                        |
|    지출 통계    |  GET   | /expense/stats                              |