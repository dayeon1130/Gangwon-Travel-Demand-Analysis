# Gangwon-Travel-Demand-Analysis
A data analysis project visualizing regional and seasonal travel demand patterns in Gangwon-do using Tableau.
import pandas as pd
df = pd.read_csv("C:\\Users\\dy041\\Downloads\\2021.csv", encoding='cp949')
df.head()
# 현재 컬럼명 전체 확인
print(df.columns.tolist())
# 사용할 변수 선택
df1 = df[['D_TRA1_SMONTH', 'D_TRA1_1_SPOT', 'D_TRA1_ONE_COST',
         'A1_1', 'BAGE', 'BSEX', '국내_숙박여부', 'MON_EXP_1','MON_EXP_2','MON_EXP_4']]

# 결측치 처리: 정수형 변수는 0으로, 범주형 변수는 '결측' 또는 -1 등으로 처리 가능
# 여기서는 간단히 모든 결측치를 -1로 채움 (원하시면 다른 방식도 가능)
df1 = df1.fillna(-1)

# 정수형으로 변환 (nullable 정수형: 결측 허용 시 'Int64' 사용 가능)
df1 = df1.astype(int)

# 범주형으로 바꿀 변수 목록
cat_vars = ['D_TRA1_1_SPOT', 'A1_1', 'BSEX', '국내_숙박여부', 'MON_EXP_1','MON_EXP_2','MON_EXP_4']

# 범주형으로 변환
df1[cat_vars] = df1[cat_vars].astype('category')

#강원도만 남겨두기
# 1. 'D_TRA1_1_SPOT' 값이 '32'로 시작하는 행만 선택
df_32 = df1[df1['D_TRA1_1_SPOT'].astype(str).str.startswith('32')].copy()

# 2. 지역 코드-시군구명 매핑 딕셔너리 정의
code_to_region = {
    '030': '강릉시',
    '040': '동해시',
    '070': '삼척시',
    '060': '속초시',
    '020': '원주시',
    '010': '춘천시',
    '050': '태백시',
    '400': '고성군',
    '380': '양구군',
    '410': '양양군',
    '330': '영월군',
    '390': '인제군',
    '350': '정선군',
    '360': '철원군',
    '340': '평창군',
    '310': '홍천군',
    '370': '화천군',
    '320': '횡성군'
}

# 3. 'D_TRA1_1_SPOT'에서 마지막 3자리 추출 후 매핑
df_32['시군구'] = df_32['D_TRA1_1_SPOT'].astype(str).str[-3:].map(code_to_region)
계절변수 추가
def get_season(month):
    if month in [12, 1, 2]:
        return '겨울'
    elif month in [3, 4, 5]:
        return '봄'
    elif month in [6, 7, 8]:
        return '여름'
    elif month in [9, 10, 11]:
        return '가을'
    else:
        return '기타'

df_32.loc[:, '계절'] = df_32['D_TRA1_SMONTH'].apply(get_season)
df_32['계절'].value_counts()
df_32['시군구'].value_counts()

#여행목적 변수 추가
def get_trip_purpose(row):
    if (row['MON_EXP_1'] == 1) or (row['MON_EXP_2'] == 1) or (row['MON_EXP_4'] == 1):
        return '관광'
    elif (row['MON_EXP_1'] == 2) and (row['MON_EXP_2'] == 2) and (row['MON_EXP_4'] == 2):
        return '단순 방문'
    else:
        return '기타'

df_32['여행목적'] = df.apply(get_trip_purpose, axis=1)

df_32['여행목적'].value_counts()

#이용 교통수단
def map_transport(val):
    if val == 1:
        return '자가용'
    elif val == 2:
        return '철도'
    elif val in [6, 7]:
        return '버스'
    else:
        return '기타'

df_32['교통수단'] = df_32['A1_1'].apply(map_transport)


df_32['교통수단'].value_counts()

#컬럼명 변경
df_32.rename(columns={
    'D_TRA1_SMONTH': '월',
    'D_TRA1_1_SPOT': '지역',
    'D_TRA1_ONE_COST': '1인당 지출',
    'BAGE': '연령대',
    'BSEX': '성별'
}, inplace=True)

# 2. 필요 없는 컬럼 삭제
df_32.drop(columns=['A1_1', 'MON_EXP_1', 'MON_EXP_2', 'MON_EXP_4'], inplace=True)

print(df_32.columns)

#숙박 형태
df_32['숙박형태'] = df_32['국내_숙박여부'].map({1: '숙박', 2: '당일', -1: '기타'})
df_32['숙박형태'].value_counts()
# 1: 숙박, 2: 당일, -1: 기타

df_32.drop(columns=['국내_숙박여부'], inplace=True)
df_32.to_csv("강원도_2021.csv", index=False, encoding="utf-8-sig")
# 결과 확인
print(df_32[['D_TRA1_1_SPOT', '시군구']].head())
