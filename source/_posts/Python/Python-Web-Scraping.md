---
title: Python Web Scraping
date: 2025-10-12 17:04:53
description: A practical guide to Python web scraping with requests and BeautifulSoup, featuring real-world examples and dynamic page scraping with Selenium and Playwright.
tags: [updating]
index_img: https://github.com/Richard110206/Blog-image/blob/main/cover/Web%20Scraping.png?raw=true
category: Python
category_bar: true
---

### 静态页面爬取

浏览器访问网页的本质，是向服务器发送一个 HTTP 请求，服务器收到后返回 HTTP 响应（也就是我们在浏览器里看到的页面内容）。Python 的 `requests` 库让我们能用代码完成同样的过程。
```python
import requests
response=requests.get('https://sighingfield.tech/')
print(response)
print(response.status_code)
```
服务器返回响应时会附带一个**状态码**，用来表示请求的处理结果：
|状态码|含义|
|:-:|:-:|
|2xx|请求成功|
|4xx|客户端错误|
|5xx|服务器错误|
```text
<Response [200]>
200
# 状态码 200 表示请求成功
```
所以我们可以根据**状态码的范围**判断请求是否成功：
```python
import requests
response=requests.get('https://sighingfield.tech/')
if response.status_code>=200 and response.status_code<400:
    print("请求成功") # 获取响应内容
elif response.status_code>=400 and response.status_code<500:
    print("请求失败，客户端错误")
elif response.status_code >=500:
    print("请求失败，服务器错误")
```

上面这种范围判断其实有点繁琐，更简单的做法是直接用 `response.ok`：当状态码在 200~399 之间时它返回 `True`，否则返回 `False`。
```python
import requests
response=requests.get('https://sighingfield.tech/')
if response.ok:
    print("请求成功")
else:
    print("请求失败")
```

前面这几次请求用的都是默认请求头，但 `requests` 也允许我们**自定义请求头**。这样做最大的好处是可以把爬虫程序**伪装成正常浏览器**，避免被服务器识别为机器人而拒绝访问——有些服务器会通过请求头里的 `User-Agent` 字段判断请求方是不是真实浏览器，只服务于「真人用户」。
{%note info%}
**如何获取 User-Agent**：在浏览器中打开任意网页 → 右键「检查」（或直接按 `F12`）→ 切换到「网络 / Network」面板 → 任选一条请求，把请求头中 `User-Agent:` 后面的那串字符串复制出来即可。
{%endnote%}
```python
import requests
headers={
    "User-Agent":"Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/141.0.0.0 Safari/537.36 Edg/141.0.0.0"
}
response=requests.get('https://movie.douban.com/top250',headers=headers)
print(response.status_code)
```
`requests` 拿到的只是 HTML 字符串，要从中提取信息还得靠 `BeautifulSoup`。它本质上是一个 HTML **解析器**，能把看上去杂乱的 HTML 字符串解析成一棵**树形结构**，让我们可以按标签名、属性、CSS 选择器等方式精确地定位元素。
```python
import requests
from bs4 import BeautifulSoup
headers={
    "User-Agent":"Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/141.0.0.0 Safari/537.36 Edg/141.0.0.0"
}
content=requests.get('https://movie.douban.com/top250',headers=headers).text
soup=BeautifulSoup(content,"html.parser")
print(soup.p)
# 返回 html 中第一个 p 标签的内容
```

`soup.p` 只能拿到第一个匹配的标签，而 `find_all()` 会返回**所有匹配的标签**。要从一堆 HTML 里准确提取目标信息，关键在于**先观察网页源代码**——分析目标信息的标签结构特点（标签类型、class 名、嵌套层级等），再据此选择合适的提取方式。
```python
import requests
from bs4 import BeautifulSoup
headers={
    "User-Agent":"Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/141.0.0.0 Safari/537.36 Edg/141.0.0.0"
}
content=requests.get('https://books.toscrape.com',headers=headers).text
soup=BeautifulSoup(content,"html.parser")
all_title=soup.find_all('h3')
for title in all_title:
    link=title.find("a")
    print(link.string)
```
```text
A Light in the ...
Tipping the Velvet
Soumission
Sharp Objects
Sapiens: A Brief History ...
The Requiem Red
The Dirty Little Secrets ...
The Coming Woman: A ...
The Boys in the ...
```

#### 实战：爬取豆瓣 Top250 的电影名
```python
import requests
from bs4 import BeautifulSoup
headers={
    "User-Agent":"Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/141.0.0.0 Safari/537.36 Edg/141.0.0.0"
}
for start_num in range(0,250,25):
    response = requests.get(f"https://movie.douban.com/top250?start={start_num}", headers=headers)
    soup = BeautifulSoup(response.content, "html.parser")
    all_titles = soup.find_all("span", attrs={"class": "title"})
    for title in all_titles:
        if "/" not in title.text:
            print(title.text)
```
```text
肖申克的救赎
霸王别姬
泰坦尼克号
阿甘正传
千与千寻
```

下面对关键代码进行解析：
```python
for start_num in range(0,250,25):
    response = requests.get(f"https://movie.douban.com/top250?start={start_num}", headers=headers)
```
若没有这个外层循环，就只能爬取 Top250 第一页的 25 部电影。通过**观察每一页 URL 的变化**可以发现，URL 中只有 `start=` 后面的数字不同（每翻一页递增 25），因此可以通过循环来爬取所有页面的电影名。

```python
all_titles = soup.find_all("span", attrs={"class": "title"})
```
提取所有标签为 `span` 且类名为 `title` 的标签，这些标签中包含了电影名。
```python
for title in all_titles:
    if "/" not in title.text:
        print(title.text)
```
若直接进行打印则会将电影的原版名打印出来：
```text
肖申克的救赎
 / The Shawshank Redemption
霸王别姬
泰坦尼克号
 / Titanic
阿甘正传
 / Forrest Gump
千与千寻
 / 千と千尋の神隠し
```
而我们现在只需要中文电影名，所以可以通过判断电影名中是否包含 `/` 来进行过滤。

### 调用 API

有些网站会直接开放数据接口（API），返回的不再是 HTML，而是**结构化的 JSON 数据**——这种情况下我们完全不需要 `BeautifulSoup`，用 `requests` 拿到响应后调用 `response.json()` 就能得到字典/列表，直接按键名取值即可。下面以 `wttr.in` 天气查询接口为例：

```python
import requests
def get_weather(city:str)->str:
    """
    通过调用 wttr.in API 查询真实的天气信息。
    """
    url=f"https://wttr.in/{city}?format=j1"

    try:
        response=requests.get(url)
        response.raise_for_status()
        data=response.json()
        # 发起网络请求、检查状态码
        print(response)
        print(response.status_code)
        print(data)

        # 提取当前天气状况
        current_condition=data['current_condition'][0]
        weather_desc=current_condition['weatherDesc'][0]['value']
        temp_c=current_condition['temp_C']

        return f"{city}当前天气：{weather_desc}，气温{temp_c}摄氏度"
    
    except requests.exceptions.RequestException as e:
        # 处理网络错误
        return f"错误，查询天气时遇到网络问题-{e}"
    except (KeyError,IndexError) as e:
        # 处理数据解析错误
        return f"错误：解析天气数据失败-{e}"

print (get_weather('南京'))
```

调用 `wttr.in` API 获取实时天气数据时，我们可以通过打印返回的结果来查看 `data` 的结构。该结果是一个由字典和列表相互嵌套组成的复杂结构。明确其层级关系后，即可**根据键名和索引**准确提取所需字段的信息。

```text
<Response [200]>
200
{'current_condition': [{'FeelsLikeC': '9', 'FeelsLikeF': '48', 'cloudcover': '0', 'humidity': '62', 'localObsDateTime': '2026-01-15 07:47 PM', 'observation_time': '11:47 AM', 'precipInches': '0.0', 'precipMM': '0.0', 'pressure': '1016', 'pressureInches': '30', 'temp_C': '9', 'temp_F': '49', 'uvIndex': '0', 'visibility': '9', 'visibilityMiles': '5', 'weatherCode': '113', 'weatherDesc': [{'value': 'Clear'}], 'weatherIconUrl': [{'value': ''}], 'winddir16Point': 'ESE', 'winddirDegree': '109', 'windspeedKmph': '5', 'windspeedMiles': '3'}], 'nearest_area': [{'areaName': [{'value': 'Nanjing'}], 'country': [{'value': 'China'}], 'latitude': '32.062', 'longitude': '118.778', 'population': '3087010', 'region': [{'value': 'Jiangsu'}], 'weatherUrl': [{'value': ''}]}], 'request': [{'query': 'Lat 32.06 and Lon 118.79', 'type': 'LatLon'}], 'weather': [{'astronomy': [{'moon_illumination': '13', 'moon_phase': 'Waning Crescent', 'moonrise': '04:14 AM', 'moonset': '02:01 PM', 'sunrise': '07:06 AM', 'sunset': '05:23 PM'}], 'avgtempC': '13', 'avgtempF': '56', 'date': '2026-01-15', 'hourly': [{'DewPointC': '-2', 'DewPointF': '28', 'FeelsLikeC': '10', 'FeelsLikeF': '51', 'HeatIndexC': '11', 'HeatIndexF': '53', 'WindChillC': '10', 'WindChillF': '51', 'WindGustKmph': '20', 'WindGustMiles': '13', 'chanceoffog': '0', 'chanceoffrost': '0', 'chanceofhightemp': '0', 'chanceofovercast': '0', 'chanceofrain': '0', 'chanceofremdry': '80', 'chanceofsnow': '0', 'chanceofsunshine': '85', 'chanceofthunder': '0', 'chanceofwindy': '0', 'cloudcover': '3', 'diffRad': '0.0', 'humidity': '38', 'precipInches': '0.0', 'precipMM': '0.0', 'pressure': '1016', 'pressureInches': '30', 'shortRad': '0.0', 'tempC': '11', 'tempF': '53', 'time': '0', 'uvIndex': '0', 'visibility': '10', 'visibilityMiles': '6', 'weatherCode': '113', 'weatherDesc': [{'value': 'Clear '}], 'weatherIconUrl': [{'value': ''}], 'winddir16Point': 'SSW', 'winddirDegree': '212', 'windspeedKmph': '10', 'windspeedMiles': '6'}, {'DewPointC': '-1', 'DewPointF': '31', 'FeelsLikeC': '10', 'FeelsLikeF': '50', 'HeatIndexC': '10', 'HeatIndexF': '51', 'WindChillC': '10', 'WindChillF': '50', 'WindGustKmph': '14', 'WindGustMiles': '9', 'chanceoffog': '0', 'chanceoffrost': '0', 'chanceofhightemp': '0', 'chanceofovercast': '0', 'chanceofrain': '0', 'chanceofremdry': '92', 'chanceofsnow': '0', 'chanceofsunshine': '90', 'chanceofthunder': '0', 'chanceofwindy': '0', 'cloudcover': '6', 'diffRad': '0.0', 'humidity': '46', 'precipInches': '0.0', 'precipMM': '0.0', 'pressure': '1016', 'pressureInches': '30', 'shortRad': '0.0', 'tempC': '10', 'tempF': '51', 'time': '300', 'uvIndex': '0', 'visibility': '10', 'visibilityMiles': '6', 'weatherCode': '113', 'weatherDesc': [{'value': 'Clear '}], 'weatherIconUrl': [{'value': ''}], 'winddir16Point': 'WSW', 'winddirDegree': '255', 'windspeedKmph': '7', 'windspeedMiles': '4'}, {'DewPointC': '-0', 'DewPointF': '32', 'FeelsLikeC': '8', 'FeelsLikeF': '46', 'HeatIndexC': '9', 'HeatIndexF': '48', 'WindChillC': '8', 'WindChillF': '46', 'WindGustKmph': '17', 'WindGustMiles': '10', 'chanceoffog': '0', 'chanceoffrost': '0', 'chanceofhightemp': '0', 'chanceofovercast': '0', 'chanceofrain': '0', 'chanceofremdry': '89', 'chanceofsnow': '0', 'chanceofsunshine': '88', 'chanceofthunder': '0', 'chanceofwindy': '0', 'cloudcover': '0', 'diffRad': '0.0', 'humidity': '52', 'precipInches': '0.0', 'precipMM': '0.0', 'pressure': '1017', 'pressureInches': '30', 'shortRad': '0.0', 'tempC': '9', 'tempF': '48', 'time': '600', 'uvIndex': '0', 'visibility': '10', 'visibilityMiles': '6', 'weatherCode': '113', 'weatherDesc': [{'value': 'Clear '}], 'weatherIconUrl': [{'value': ''}], 'winddir16Point': 'W', 'winddirDegree': '261', 'windspeedKmph': '8', 'windspeedMiles': '5'}, {'DewPointC': '-1', 'DewPointF': '31', 'FeelsLikeC': '11', 'FeelsLikeF': '52', 'HeatIndexC': '11', 'HeatIndexF': '52', 'WindChillC': '11', 'WindChillF': '52', 'WindGustKmph': '7', 'WindGustMiles': '4', 'chanceoffog': '0', 'chanceoffrost': '0', 'chanceofhightemp': '0', 'chanceofovercast': '0', 'chanceofrain': '0', 'chanceofremdry': '88', 'chanceofsnow': '0', 'chanceofsunshine': '94', 'chanceofthunder': '0', 'chanceofwindy': '0', 'cloudcover': '0', 'diffRad': '55.8', 'humidity': '44', 'precipInches': '0.0', 'precipMM': '0.0', 'pressure': '1018', 'pressureInches': '30', 'shortRad': '201.4', 'tempC': '11', 'tempF': '52', 'time': '900', 'uvIndex': '1', 'visibility': '10', 'visibilityMiles': '6', 'weatherCode': '113', 'weatherDesc': [{'value': 'Sunny'}], 'weatherIconUrl': [{'value': ''}], 'winddir16Point': 'W', 'winddirDegree': '265', 'windspeedKmph': '5', 'windspeedMiles': '3'}, {'DewPointC': '-5', 'DewPointF': '24', 'FeelsLikeC': '17', 'FeelsLikeF': '62', 'HeatIndexC': '17', 'HeatIndexF': '62', 'WindChillC': '17', 'WindChillF': '62', 'WindGustKmph': '9', 'WindGustMiles': '6', 'chanceoffog': '0', 'chanceoffrost': '0', 'chanceofhightemp': '0', 'chanceofovercast': '0', 'chanceofrain': '0', 'chanceofremdry': '80', 'chanceofsnow': '0', 'chanceofsunshine': '91', 'chanceofthunder': '0', 'chanceofwindy': '0', 'cloudcover': '3', 'diffRad': '82.5', 'humidity': '23', 'precipInches': '0.0', 'precipMM': '0.0', 'pressure': '1017', 'pressureInches': '30', 'shortRad': '422.6', 'tempC': '17', 'tempF': '62', 'time': '1200', 'uvIndex': '3', 'visibility': '10', 'visibilityMiles': '6', 'weatherCode': '113', 'weatherDesc': [{'value': 'Sunny'}], 'weatherIconUrl': [{'value': ''}], 'winddir16Point': 'W', 'winddirDegree': '266', 'windspeedKmph': '8', 'windspeedMiles': '5'}, {'DewPointC': '-7', 'DewPointF': '20', 'FeelsLikeC': '19', 'FeelsLikeF': '66', 'HeatIndexC': '19', 'HeatIndexF': '66', 'WindChillC': '19', 'WindChillF': '66', 'WindGustKmph': '10', 'WindGustMiles': '6', 'chanceoffog': '0', 'chanceoffrost': '0', 'chanceofhightemp': '0', 'chanceofovercast': '0', 'chanceofrain': '0', 'chanceofremdry': '84', 'chanceofsnow': '0', 'chanceofsunshine': '92', 'chanceofthunder': '0', 'chanceofwindy': '0', 'cloudcover': '11', 'diffRad': '84.3', 'humidity': '17', 'precipInches': '0.0', 'precipMM': '0.0', 'pressure': '1016', 'pressureInches': '30', 'shortRad': '451.6', 'tempC': '19', 'tempF': '66', 'time': '1500', 'uvIndex': '1', 'visibility': '10', 'visibilityMiles': '6', 'weatherCode': '113', 'weatherDesc': [{'value': 'Sunny'}], 'weatherIconUrl': [{'value': ''}], 'winddir16Point': 'NW', 'winddirDegree': '306', 'windspeedKmph': '8', 'windspeedMiles': '5'}, {'DewPointC': '-6', 'DewPointF': '21', 'FeelsLikeC': '15', 'FeelsLikeF': '59', 'HeatIndexC': '15', 'HeatIndexF': '59', 'WindChillC': '15', 'WindChillF': '59', 'WindGustKmph': '9', 'WindGustMiles': '5', 'chanceoffog': '0', 'chanceoffrost': '0', 'chanceofhightemp': '0', 'chanceofovercast': '0', 'chanceofrain': '0', 'chanceofremdry': '86', 'chanceofsnow': '0', 'chanceofsunshine': '88', 'chanceofthunder': '0', 'chanceofwindy': '0', 'cloudcover': '12', 'diffRad': '47.4', 'humidity': '22', 'precipInches': '0.0', 'precipMM': '0.0', 'pressure': '1017', 'pressureInches': '30', 'shortRad': '213.2', 'tempC': '15', 'tempF': '59', 'time': '1800', 'uvIndex': '0', 'visibility': '10', 'visibilityMiles': '6', 'weatherCode': '113', 'weatherDesc': [{'value': 'Clear '}], 'weatherIconUrl': [{'value': ''}], 'winddir16Point': 'E', 'winddirDegree': '81', 'windspeedKmph': '4', 'windspeedMiles': '3'}, {'DewPointC': '-6', 'DewPointF': '21', 'FeelsLikeC': '13', 'FeelsLikeF': '55', 'HeatIndexC': '13', 'HeatIndexF': '55', 'WindChillC': '13', 'WindChillF': '55', 'WindGustKmph': '13', 'WindGustMiles': '8', 'chanceoffog': '0', 'chanceoffrost': '0', 'chanceofhightemp': '0', 'chanceofovercast': '0', 'chanceofrain': '0', 'chanceofremdry': '92', 'chanceofsnow': '0', 'chanceofsunshine': '94', 'chanceofthunder': '0', 'chanceofwindy': '0', 'cloudcover': '11', 'diffRad': '0.0', 'humidity': '26', 'precipInches': '0.0', 'precipMM': '0.0', 'pressure': '1017', 'pressureInches': '30', 'shortRad': '0.0', 'tempC': '13', 'tempF': '55', 'time': '2100', 'uvIndex': '0', 'visibility': '10', 'visibilityMiles': '6', 'weatherCode': '113', 'weatherDesc': [{'value': 'Clear '}], 'weatherIconUrl': [{'value': ''}], 'winddir16Point': 'SE', 'winddirDegree': '128', 'windspeedKmph': '6', 'windspeedMiles': '4'}], 'maxtempC': '19', 'maxtempF': '66', 'mintempC': '8', 'mintempF': '47', 'sunHour': '10.0', 'totalSnow_cm': '0.0', 'uvIndex': '1'}, {'astronomy': [{'moon_illumination': '8', 'moon_phase': 'Waning Crescent', 'moonrise': '05:10 AM', 'moonset': '02:51 PM', 'sunrise': '07:06 AM', 'sunset': '05:24 PM'}], 'avgtempC': '14', 'avgtempF': '57', 'date': '2026-01-16', 'hourly': [{'DewPointC': '-5', 'DewPointF': '23', 'FeelsLikeC': '10', 'FeelsLikeF': '51', 'HeatIndexC': '11', 'HeatIndexF': '52', 'WindChillC': '10', 'WindChillF': '51', 'WindGustKmph': '17', 'WindGustMiles': '11', 'chanceoffog': '0', 'chanceoffrost': '0', 'chanceofhightemp': '0', 'chanceofovercast': '38', 'chanceofrain': '0', 'chanceofremdry': '89', 'chanceofsnow': '0', 'chanceofsunshine': '77', 'chanceofthunder': '0', 'chanceofwindy': '0', 'cloudcover': '32', 'diffRad': '0.0', 'humidity': '31', 'precipInches': '0.0', 'precipMM': '0.0', 'pressure': '1017', 'pressureInches': '30', 'shortRad': '0.0', 'tempC': '11', 'tempF': '52', 'time': '0', 'uvIndex': '0', 'visibility': '10', 'visibilityMiles': '6', 'weatherCode': '116', 'weatherDesc': [{'value': 'Partly Cloudy '}], 'weatherIconUrl': [{'value': ''}], 'winddir16Point': 'SE', 'winddirDegree': '130', 'windspeedKmph': '8', 'windspeedMiles': '5'}, {'DewPointC': '-4', 'DewPointF': '25', 'FeelsLikeC': '8', 'FeelsLikeF': '47', 'HeatIndexC': '10', 'HeatIndexF': '49', 'WindChillC': '8', 'WindChillF': '47', 'WindGustKmph': '19', 'WindGustMiles': '12', 'chanceoffog': '0', 'chanceoffrost': '0', 'chanceofhightemp': '0', 'chanceofovercast': '33', 'chanceofrain': '0', 'chanceofremdry': '80', 'chanceofsnow': '0', 'chanceofsunshine': '84', 'chanceofthunder': '0', 'chanceofwindy': '0', 'cloudcover': '52', 'diffRad': '0.0', 'humidity': '39', 'precipInches': '0.0', 'precipMM': '0.0', 'pressure': '1016', 'pressureInches': '30', 'shortRad': '0.0', 'tempC': '10', 'tempF': '49', 'time': '300', 'uvIndex': '0', 'visibility': '10', 'visibilityMiles': '6', 'weatherCode': '116', 'weatherDesc': [{'value': 'Partly Cloudy '}], 'weatherIconUrl': [{'value': ''}], 'winddir16Point': 'SE', 'winddirDegree': '126', 'windspeedKmph': '9', 'windspeedMiles': '6'}, {'DewPointC': '-2', 'DewPointF': '28', 'FeelsLikeC': '8', 'FeelsLikeF': '46', 'HeatIndexC': '9', 'HeatIndexF': '48', 'WindChillC': '8', 'WindChillF': '46', 'WindGustKmph': '15', 'WindGustMiles': '9', 'chanceoffog': '0', 'chanceoffrost': '0', 'chanceofhightemp': '0', 'chanceofovercast': '31', 'chanceofrain': '0', 'chanceofremdry': '90', 'chanceofsnow': '0', 'chanceofsunshine': '86', 'chanceofthunder': '0', 'chanceofwindy': '0', 'cloudcover': '32', 'diffRad': '0.0', 'humidity': '46', 'precipInches': '0.0', 'precipMM': '0.0', 'pressure': '1016', 'pressureInches': '30', 'shortRad': '0.0', 'tempC': '9', 'tempF': '48', 'time': '600', 'uvIndex': '0', 'visibility': '10', 'visibilityMiles': '6', 'weatherCode': '116', 'weatherDesc': [{'value': 'Partly Cloudy '}], 'weatherIconUrl': [{'value': ''}], 'winddir16Point': 'SE', 'winddirDegree': '130', 'windspeedKmph': '7', 'windspeedMiles': '4'}, {'DewPointC': '-1', 'DewPointF': '30', 'FeelsLikeC': '11', 'FeelsLikeF': '53', 'HeatIndexC': '12', 'HeatIndexF': '53', 'WindChillC': '11', 'WindChillF': '53', 'WindGustKmph': '10', 'WindGustMiles': '6', 'chanceoffog': '0', 'chanceoffrost': '0', 'chanceofhightemp': '0', 'chanceofovercast': '32', 'chanceofrain': '0', 'chanceofremdry': '85', 'chanceofsnow': '0', 'chanceofsunshine': '88', 'chanceofthunder': '0', 'chanc
南京当前天气：Clear，气温9摄氏度
```

### 爬取动态渲染页面

前面我们用 `requests` + `BeautifulSoup` 顺利爬取了豆瓣 Top250 和图书网站，但你会发现，**这套方法并不是万能的**。试着用同样的代码去爬取 B 站首页的视频列表、微博热搜、小红书笔记，或者任何一个由 React/Vue 构建的单页应用（SPA），你会拿到一份**几乎为空的 HTML 骨架**——你想要的内容根本不在源代码里。

{%note info%}
**根本原因：服务端渲染 vs 客户端渲染**

| 渲染方式 | 数据在哪 | `requests` 能抓吗？ |
|:--:|:--|:--:|
| **SSR（服务端渲染）** | 数据直接写在返回的 HTML 里 | ✅ 能 |
| **CSR（客户端渲染）** | HTML 只是空壳，数据由浏览器执行 JS 后通过 AJAX 二次请求拿到 | ❌ 不能 |

豆瓣 Top250 是 SSR，所以一发请求就拿到完整页面；而 B 站、微博是 CSR，`requests` 拿到的只是 JS 还未执行的 HTML 外壳，自然什么都提取不到。
{%endnote%}

判断一个页面是不是 CSR 最简单的方法：右键「查看网页源代码」→ `Ctrl+F` 搜索页面上的一段具体文字，搜不到就是 CSR。下面我们以官方的 CSR 演示站 [quotes.toscrape.com/js/](http://quotes.toscrape.com/js/) 为例，演示三种解决方案。

#### 用 `requests` 直接试一下（验证 CSR 问题）

```python
import requests
from bs4 import BeautifulSoup

headers = {"User-Agent": "Mozilla/5.0"}
response = requests.get("http://quotes.toscrape.com/js/", headers=headers)
soup = BeautifulSoup(response.text, "html.parser")
quotes = soup.find_all("div", class_="quote")
print(f"抓到的 quote 数量：{len(quotes)}")
```
```text
抓到的 quote 数量：0
```
浏览器里明明能看到几十条名言，但代码却抓到 0 条——这就是典型的 CSR 页面。下面看看怎么解决。

#### 方案一：抓包找接口（首选，效率最高）

CSR 页面的数据本质上是一次 AJAX 请求拿到的 JSON。**既然数据本身就是结构化的 JSON，我们直接找到这个接口调用即可，没必要再解析 HTML**。

操作方法：在目标页面按 `F12` → 切换到 **Network（网络）** 面板 → 筛选 **Fetch/XHR** → 刷新页面 → 逐个点开请求查看 **Response**，找到返回目标数据的那条。

```python
import requests

# 这是 quotes.toscrape.com/js/ 在浏览器里实际调用的接口
url = "http://quotes.toscrape.com/api/quotes"
headers = {"User-Agent": "Mozilla/5.0"}
params = {"page": 1}

response = requests.get(url, headers=headers, params=params)
data = response.json()   # 直接拿到 JSON，无需 BeautifulSoup

for quote in data["quotes"]:
    print(quote["text"][:50], "——", quote["author"]["name"])
```
```text
“The world as we have created it is a process of o —— Albert Einstein
“It is our choices, Harry, that show what we truly  —— J.K. Rowling
“There are only two ways to live your life. One is  —— Albert Einstein
...
```
关键点在 `response.json()`：返回的本身就是结构化字典/列表，可以直接通过键名索引取值，比解析 HTML 方便得多。

{%note warning%}
**实际项目里的坑**：真实的接口往往会校验 `Referer`、`Cookie`，甚至要求带 `sign`、`_signature` 这类由前端 JS 加密生成的签名参数。遇到加密签名时，要么逆向 JS 算法（成本高），要么直接放弃走接口方案，改用下面的浏览器自动化。
{%endnote%}

#### 方案二：Playwright（新项目首选的浏览器自动化）

接口走不通时，就用**浏览器自动化**——让程序启动一个真实浏览器，等 JS 执行完再拿 HTML。Playwright 是微软开源的新一代工具，相比 Selenium，**API 更现代、自带浏览器内核、无需手动装驱动**。

```bash
pip install playwright
playwright install     # 一次性下载 Chromium / Firefox / WebKit 三个内核
```

```python
from playwright.sync_api import sync_playwright
from bs4 import BeautifulSoup

with sync_playwright() as p:
    browser = p.chromium.launch(headless=True)   # headless=False 可以看到浏览器窗口，方便调试
    page = browser.new_page()
    page.goto("http://quotes.toscrape.com/js/")

    page.wait_for_selector(".quote")   # 关键：等 JS 把目标元素渲染出来

    html = page.content()              # 拿到渲染完成后的完整 HTML
    browser.close()

soup = BeautifulSoup(html, "html.parser")
for quote in soup.select(".quote"):
    text = quote.select_one(".text").string
    author = quote.select_one(".author").string
    print(text[:40], "——", author)
```
```text
“The world as we have created it is a process —— Albert Einstein
“It is our choices, Harry, that show what —— J.K. Rowling
“There are only two ways to live your lif —— Albert Einstein
...
```
下面对关键代码进行解析：
```python
browser = p.chromium.launch(headless=True)
```
启动一个无头（不显示窗口）的 Chromium 浏览器。调试阶段可以改成 `headless=False`，肉眼看程序到底点到了哪里。

```python
page.wait_for_selector(".quote")
```
**这是和静态爬取最大的区别**：`requests.get` 拿到 HTML 时数据可能还没加载完，而 `wait_for_selector` 会阻塞当前线程，直到 `.quote` 这个元素真正出现在页面上才继续往下走，避免拿到空页面。

```python
html = page.content()
```
拿到 JS 渲染完后的最终 HTML，**接下来的解析流程就和静态页面完全一致了**——所以前面学过的 `BeautifulSoup`、`find_all`、`select` 在这里仍然适用。

Playwright 还能轻松搞定滚动加载、点击翻页这类需要交互的场景：
```python
# 模拟点击「Next」按钮翻页
page.click("css=.next > a")
page.wait_for_selector(".quote")
```

#### 方案三：Selenium（经典方案，老项目兼容性好）

Selenium 是浏览器自动化的元老，教程多、生态成熟，但**需要单独下载浏览器驱动（chromedriver）且版本必须匹配**，体验不如 Playwright 顺滑。维护老项目或要用 Selenium Grid 集群时才首选它。

```bash
pip install selenium
```
```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
from bs4 import BeautifulSoup

options = webdriver.ChromeOptions()
options.add_argument("--headless")
options.add_argument("--disable-blink-features=AutomationControlled")   # 隐藏自动化特征，绕过部分反爬

driver = webdriver.Chrome(options=options)   # Selenium 4.6+ 内置 driver manager，无需手动装 chromedriver
driver.get("http://quotes.toscrape.com/js/")

WebDriverWait(driver, 10).until(   # 显式等待：最多 10 秒内等到目标元素出现
    EC.presence_of_element_located((By.CSS_SELECTOR, ".quote"))
)

soup = BeautifulSoup(driver.page_source, "html.parser")
for quote in soup.select(".quote"):
    print(quote.select_one(".text").string[:40], "——", quote.select_one(".author").string)

driver.quit()   # 别忘了关闭，否则浏览器进程会一直留在后台
```
```text
“The world as we have created it is a process —— Albert Einstein
“It is our choices, Harry, that show what —— J.K. Rowling
...
```

#### 三种方案怎么选

| 维度 | 找接口（`requests`） | Playwright | Selenium |
|:--:|:--:|:--:|:--:|
| **速度** | ⚡ 极快（毫秒级） | 秒级 | 秒级 |
| **资源占用** | 极低 | 较高（启动浏览器） | 较高（启动浏览器） |
| **开发难度** | 看接口是否加密 | 简单 | 简单 |
| **抗风控能力** | 弱 | 强（真实浏览器） | 强（真实浏览器） |
| **适用场景** | 数据量大的批量抓取 | 新项目首选 | 老项目维护 |

**选型流程**：先用 `requests` 试一下 → 抓不到就看 F12 有没有现成可调的 API 接口 → 接口被加密就用 Playwright。除非维护老代码，否则不必再首选 Selenium。

### 开源框架：MediaCrawler

前面讲的都是从零开始写爬虫。但如果你的目标是**小红书、抖音、B 站、微博、知乎、贴吧、快手**这些主流社交平台，**完全不需要自己造轮子**——这些平台的接口签名算法极其复杂（JS 混淆 + 动态密钥 + 设备指纹），自己逆向可能要花几周。这时可以直接用社区已经做好的开源框架 [MediaCrawler](https://github.com/NanmiCoder/MediaCrawler)（截至 2026 年 7 月，43K+ Star）。

{%note info%}
**MediaCrawler 的核心思路**：用 Playwright 启动一个真实浏览器 → 手动扫码/短信登录 → **保留登录态后的浏览器上下文**，直接在里面执行 JS 表达式拿到签名参数 → 再用这些参数去调平台的真实接口。

这种「**用登录态绕过 JS 逆向**」的设计是它最大的亮点——不需要破解任何加密算法，门槛极低，效果却和真人在浏览器里操作一模一样。
{%endnote%}

**支持的平台与功能**：

| 平台 | 关键词搜索 | 指定帖子 ID | 二级评论 | 创作者主页 | 登录态缓存 | IP 代理池 |
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| 小红书 / 抖音 / 快手 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| B 站 / 微博 / 知乎 / 贴吧 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

数据可保存为 **CSV / JSON / JSONL / Excel / SQLite / MySQL** 任一格式。

**安装与运行**：

```bash
# 1. 克隆仓库
git clone https://github.com/NanmiCoder/MediaCrawler.git
cd MediaCrawler

# 2. 用 uv 安装依赖（推荐方式，uv 是目前最快的 Python 包管理工具）
uv sync

# 3. 以小红书为例：扫码登录 + 关键词搜索
uv run main.py --platform xhs --lt qrcode --type search
```
命令参数含义：
- `--platform xhs`：指定平台，`xhs`（小红书）/ `dy`（抖音）/ `ks`（快手）/ `bilibili` / `wb`（微博）/ `zh`（知乎）/ `tieba`
- `--lt qrcode`：登录方式（`qrcode` 扫码 / `phone` 手机号 / `cookie` 直接粘贴 Cookie）
- `--type search`：爬取类型（`search` 关键词搜索 / `detail` 指定帖子 ID / `creator` 指定创作者主页）

具体的关键词、帖子 ID、是否爬评论等细节，都在 `config/base_config.py` 里配置，注释是中文的，按需修改即可。

```python
# config/base_config.py 部分关键配置示例
KEYWORDS = "Python,爬虫"            # 搜索关键词（逗号分隔）
ENABLE_GET_COMMENTS = True         # 是否爬取评论
ENABLE_GET_SUB_COMMENTS = True     # 是否爬取二级评论
CRAWLER_TYPE = "search"            # 与命令行 --type 一致
SAVE_DATA_OPTION = "json"          # 数据保存格式：csv / json / db
```

{%note warning%}
**几点重要提醒**：
- MediaCrawler 默认使用 **CDP 模式**——连接你电脑上**已经打开并登录**的 Chrome 浏览器，复用现成的 Cookie 和登录态，进一步降低风控风险。使用前需要在 Chrome 地址栏访问 `chrome://inspect/#remote-debugging` 勾选「Allow remote debugging」
- 项目作者**明确声明仅供学习研究**，禁止商业用途，使用时务必遵守目标平台的 robots 协议和当地法律法规
- 这类项目迭代很快，平台风控也在持续升级，**遇到接口失效属正常现象**，关注仓库的 Issue 和 Release 跟进修复
{%endnote%}

### 爬虫礼仪与反爬

无论用哪种方案，请务必遵守基本的爬虫礼仪：

- **遵守 `robots.txt`**：访问 `网站域名/robots.txt` 查看对方允许/禁止抓取哪些路径
- **控制请求频率**：加上 `time.sleep()`，避免对目标服务器造成压力（一般 1~3 秒一次较为安全）
- **不抓取敏感数据**：个人隐私、登录态下的数据、付费内容等不要碰
- **不商用/不滥用**：抓到的数据仅供学习研究，切勿用于商业用途或大量分发

