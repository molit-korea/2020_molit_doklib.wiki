<pre>
<code>
import pandas as pd
import folium
from folium import Choropleth, Circle, Marker
from folium.plugins import HeatMap, MarkerCluster
</code>
</pre>

<pre>
<code>
# 지도를 생성합니다
m_1 = folium.Map(location=[36,127], tiles='openstreetmap', zoom_start=7)
m_1
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105451613-2dfd8e00-5cc0-11eb-8ac0-c8033305e8f1.png)

* location 은 지도의 초기 중앙값을 설정해줍니다. 저는 위도 36° 경도 127° 값으로 우리나라 중심부를 지정하였습니다.
* tiles 는 배경지도의 스타일을 지정해줍니다. 저는 OpenStreetMap 을 설정했으며, folium github tiles 에서 다른 옵션도 확인하실 수 있습니다.
* zoom_start 은 초기 지도의 축적 단계를 설정합니다. 값이 클수록 지도가 더 가까워집니다.

## 데이터 추가

지도에 한국도로공사에서 제공하는 RSE 좌표 데이터를 추가해보겠습니다.

제공된 테이블 정의서의 RSE 부분을 csv 형식으로 저장해서 불러왔습니다.

<pre>
<code>
RSE = pd.read_csv("/content/drive/My Drive/Colab Notebooks/데이콘/data/rse8.csv", encoding='utf-8')
RSE.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105451722-6309e080-5cc0-11eb-852f-a88ad129f43a.png)


<pre>
<code>
# 점이 너무 많으니 경부선만 보여주도록 하겠습니다.
gyungbu_line = RSE[RSE.노선번호 == 10]
gyungbu_line
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105451780-74eb8380-5cc0-11eb-9eb9-83eb534fbe31.png)



<pre>
<code>
# 지도 생성
m_2 = folium.Map(location=[36,127], tiles='cartodbpositron', zoom_start=8)

# 지도에 마커 포인트 추가
for idx, row in gyungbu_line.iterrows():
    Marker([row['위도값'], row['경도값']]).add_to(m_2)

m_2
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105451818-8b91da80-5cc0-11eb-9164-6eb31da2a032.png)

<pre>
<code>
# 배경지도 생성
m_3 = folium.Map(location=[36,127], tiles='cartodbpositron', zoom_start=8)

def color_producer(val):
    if val <= 100:
        return 'forestgreen'
    else:
        return 'darkred'

# 도로이정 값을 기준으로 100 이하는 초록색, 그외는 빨강색으로 추가했습니다.
for i in range(0,len(gyungbu_line)):
    Circle(
        location=[gyungbu_line.iloc[i]['위도값'], gyungbu_line.iloc[i]['경도값']],
        radius=20,
        color=color_producer(gyungbu_line.iloc[i]['도로이정'])).add_to(m_3)

m_3
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105451927-bda33c80-5cc0-11eb-835a-029f881b2341.png)

