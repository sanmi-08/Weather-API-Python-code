# Weather-API-Python-code
#🌤️ Instant terminal weather updates for any city worldwide. Built simply with Python and gratefully powered by the OpenWeatherMap API.                                                                                           Code:                                                                                                                                                                                                                                    
import requests
API_KEY = "9dfda38134e88a55d14fced395c39a9e"
city = input("Enter the name of city: ").strip()

if not city:
    print("Please enter a city name.")
else:
    url = "https://api.openweathermap.org/data/2.5/weather"
    params = {"q": city, "appid": API_KEY, "units": "metric"}
    try:
        response = requests.get(url, params=params, timeout=10)
        if response.status_code == 200:
            data = response.json()
            print(f"\n{city} condition :")
            print(f"🌡️ Temperature: {data['main']['temp']}°C")
            print(f"⛅ Condition: {data['weather'][0]['description'].title()}")
        else:
            print("City not found. check the spelling of city.")
    except requests.RequestException:
        print("Could not connect to the weather service. Please try again.")
