1. [https://data.london.gov.uk/](https://data.london.gov.uk/) 에서 

   * Statistics-gis-boundaries-london.zip

   * Fly-tipping Incidents (csv파일)

   검색하여 자료받기

2. csv파일 엑셀로 실행 후 삽입->피뱃테이블 선택
![캡처1](https://user-images.githubusercontent.com/112860356/189260221-378187fd-ef68-4156-966b-adcdb0ff5c3e.PNG)

피뱃테이블에서 code, year, total_action_taken 선택

![pivet_cap](https://user-images.githubusercontent.com/112860356/189915407-3770dbf6-b2ab-428d-a751-c43b205ee5c7.png)


설정한 피벳테이블을 시트로 저장(파일명의 특수기호 '_'로 대체할 것)

QGIS에서 데이터원본관리자 선택 후 London_Borough_Excluding_MHW.shp 파일 삽입

![vector_cap](https://user-images.githubusercontent.com/112860356/189915456-82bd3f68-bc72-41d0-b68c-1de2749154f9.png)

그 후 피벳테이블 파일 삽입
![pivet_add_cap](https://user-images.githubusercontent.com/112860356/189915508-88149159-871b-4890-bcb2-00b94b2cc292.png)

피벳테이블과 지도파일 결합
![pivet_join_cap](https://user-images.githubusercontent.com/112860356/189915587-0491707f-3ad9-47c3-9b4c-df0401a8007b.png)

GeoPackage파일로 결합한 파일 내보내기
![geopackage_cap](https://user-images.githubusercontent.com/112860356/189915609-c5414295-d77d-41c8-9f46-362a0478a53f.png)

데이터베이스에서 피벳테이블파일 가져오기
![pivet_geo_cap](https://user-images.githubusercontent.com/112860356/189915642-44336f88-f8f9-403c-86a5-da5ef544ade7.png)

완성된 지도파일의 속성에서 피벳테이블 값에 따른 색상변화 설정
![color_cap](https://user-images.githubusercontent.com/112860356/189915661-8952f6a2-4d83-4329-b7b9-47efd63c18de.png)

결과물
![assignment2_cap](https://user-images.githubusercontent.com/112860356/189915677-9609a1e6-3db0-4aff-ad48-1ea152de70b4.png)
