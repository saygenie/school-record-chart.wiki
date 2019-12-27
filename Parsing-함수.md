여긴 parsing.js 파일에 있는 함수와 그 함수의 return값을 정리할 페이지!

## function parsing()

- parameter: void
- returns:  **Array**.parsedData
- explains: 붙여넣기된 table로부터 파싱된 강의(연도, 학기, 학수코드, 이름, 이수구분, 학점, 평점, 재수강코드(첫수강이면 null), 삭제구분, 연도-학기)
- e.g.
```
  {
    year: "2015",
    semester: "1",
    code: "CNCE15005",
    name: "정보과학개론",
    division: "교양",
    credits: "2",
    gpa: "3",
    retakenCode: "null",
    deleted: "null",
    yearterm: "2015-1"
  }, ...
```

## function processingAll(parsedData)
- parameter: parsedData
- returns:  **Array**.processedData
- explains: 학기로 나뉜 평균학점(전체, 전공, 교양), 이수학점(전체, 전공, 교양) 
- e.g.
```
{
"yearterm":"2015-1",
"totalGpa":"2.84",
"totalCredits":19,
"generalGpa":"2.84",
"generalCredits":19,
"majorGpa":0,
"majorCredits":0
}, ...
```

## function summarizeAll(parsedData)
- parameter: parsedData
- returns:  **Array**.processedData
- explains: 전체학기로 계산한 학점평균(전체, 전공, 교양)
- e.g.
```
{"avgTotalGpa":"3.08","avgMajorGpa":"2.94","avgGeneralGpa":"3.16"
```