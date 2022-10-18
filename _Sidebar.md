###客户资料:
查询
http://localhost:8080/admin_v2.1/customerInformation/get
get
id

增加
http://localhost:8080/admin_v2.1/customerInformation/add
post
json json对象字符串
{
"id": null, "gmtCreate": 1666072860000, "gmtModify": 1666072860000, "serviceOrderId": 1000005, "mainInformation": { "prefixTitle": "miss", "gender": 0, "givenName": null, "familyName": null, "preferredNames": null, "dateOfBirth": "2022-10-17 13:50:10", "birthLocation": null, "birthCountry": null, "maritalStatus": null, "isHasNewRelationship": 0, "isLive": 0, "stateOrProvince": null }, "pastInformationList": [ { "familyName": "zhang", "givenNames": "san", "usedTypeOfName": "aa", "dateOfBirth": "2022-10-17 10:39:57" }, { "familyName": "李", "givenNames": "四", "usedTypeOfName": null, "dateOfBirth": "2022-10-17 10:39:57" } ], "chineseCommercialCode": "2020 32 000", "contactDetails": { "countryCodeAfter": null, "areaCodeAfter": null, "numberAfter": null, "countryCodeOffice": null, "areaCodeAfterOffice": null, "numberAfterOffice": null, "mobileOrCellCountryCode": null, "mobileOrCellCountryNumber": null, "email": "23@qq.com" }, "citizenshipDetails": { "isAnyCountry": 0, "notAnyCountryInformation": null, "citizenshipList": [ { "countryOfCitizenship": null, "obtained": null, "obtainedDate": null, "isHold": 0, "isHeldPassport": 0, "list": [ { "number": "111", "isShown": 0, "familyName": null, "givenName": null, "isListedOn": 0, "issueDate": null, "expiryDate": null, "status": null, "place": null } ] } ] }, "identificationNumberList": [ { "expiryDate": null, "countryOfIssue": null, "familyName": null, "givenName": null, "identificationNumber": null, "issueDate": null, "type": "1" } ], "educationList": [ { "datesFrom": null, "country": null, "courseName": null, "city": "chengdu", "street": null, "datesTo": null, "courseStatus": null, "name": null, "language": null, "postCode": null, "state": null, "type": null } ], "languageSkills": [ { "allLanguagesList": [ { "levelOfProficiency": null, "language": "English", "isMainLanguages": 0 } ], "isProficiencyEnglish": 0, "englishSkillsList": [ { "referenceNumber": null, "readingScore": null, "overallScoreOrGrade": null, "location": "shanghai", "speakingScore": null, "type": null, "listeningScore": null, "testDate": null, "writingScore": null } ], "isFirstLanguage": 0 } ], "addresses": { "isAll": 0, "currentAddressList": [ { "country": null, "addresses": "beijing", "streetLine2": null, "suburb": null, "state": null, "postCode": null, "applicantList": [ { "names": "qqq", "dataFrom": null, "dataTo": null, "legalStatus": null } ] } ], "isSamePostalAddress": 0, "isSameResidential": 0 }, "postalAddressList": [ { "country": "China", "townOrCity": null, "names": null, "state": null, "line2": null, "line1": null } ], "healthQuestions": { "allFalse": 0, "lista": [ { "name": "aa", "date": 1665974397000, "country": "China", "hapId": 123 } ], "listb": [ { "name": "aa", "reason": "aaa", "details": "qqq" } ], "listc": [ { "name": "aa", "details": "qqq" } ], "listd": null, "liste": null, "listf": null, "listg": null, "listh1": null, "listh2": null, "listh3": null, "listh4": null, "listh5": null, "listh6": null, "listh7": null, "listh8": null, "listh9": null, "listh10": null, "listh11": null, "listh12": null, "listh13": null, "listi": null, "listj": null }, "characterIssues": { "allFalse": 1, "cl1": [ { "name": "aa", "dateForm" :"2022-10-17 13:50:10", "dateTo" :"2022-10-17 13:50:10", "country" :"China", "details" :"aa" } ], "cl2": [ { "name": "aa", "country" :"China", "date" :"2022-10-17 13:50:10", "type" :"a", "details" :"aa" } ], "cl3": null, "cl4": null, "cl5": null, "cl6": null, "cl7": null, "cl8": null, "cl9": null, "cl10": null, "cl11": null, "cl12": null, "cl13": null, "cl14": null, "cl15": null, "cl16": [ { "name": "aa", "country": "China", "date": null, "type": null, "details": "aa" } ], "cl17": null, "cl18": null, "cl19": null, "cl20": null, "cl21": null, "cl22": null, "cl23": null, "cl24": null, "cl25": [ { "name": "aa", "dateForm" :"2022-10-17 13:50:10", "dateTo" :"2022-10-17 13:50:10", "country" :"China", "type": null, "details" :"aa" } ], "cl26": [ { "name": "aa", "dateForm" :"2022-10-17 13:50:10", "dateTo" :"2022-10-17 13:50:10", "country" :"China", "type": null, "nameOfOrganisation" :null, "position" :null, "countryOfDeployment" :null, "details" :"aa" } ], "cl27": null }

}

删除
http://localhost:8080/admin_v2.1/customerInformation/delete
delete
id

修改
http://localhost:8080/admin_v2.1/customerInformation/update
put
json json对象字符串