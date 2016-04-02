
```
{
  id: INT,
  geography: INT,
  survey: [
    mayor: {
      candidateType: INT,
      candidates: [
        {
          candidateId: INT,
          compositeMatchScore: INT,
          categoryMatchScores: [
            {
              categoryId: INT,
              categoryName: STRING,
              categoryMatch: INT,
              questions: [
                {
                  questionId: INT,
                  questionText: STRING,
                  candidateAnswerId: INT,
                  candidateAnswerText: STRING,
                  voterAnswerId: INT,
                  voterAnswerText: STRING
                }
                ...
              ]
            }
            ...
          ]
        }
        ...
      ]
    }
    ...
  ]
}
```
   