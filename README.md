import time
import machine
import network
from umqtt.simple import MQTTClient

# WiFi and MQTT Configuration
WIFI_SSID = "AgriNet_Field1"
WIFI_PASS = "SecureFarm123"
MQTT_BROKER = "192.168.1.50" # Gateway or Cloud IP
CLIENT_ID = "Field_Node_01"
TOPIC = b"farm/sensors"

# Hardware Setup (Analog Soil Sensor & Digital Temp Sensor)
soil_pin = machine.ADC(machine.Pin(34))
soil_pin.atten(machine.ADC.ATTN_11DB) # Full 0-3.6V range

def connect_wifi():
    wlan = network.WLAN(network.STA_IF)
    wlan.active(True)
    wlan.connect(WIFI_SSID, WIFI_PASS)
    while not wlan.isconnected():
        pass
    print("Connected to WiFi")

def read_sensors():
    # Mocking conversion logic for demonstration
    raw_moisture = soil_pin.read()
    moisture_pct = (100 - ((raw_moisture / 4095.0) * 100))
    
    # Simulating ambient temp for example completeness
    temperature = 26.5 
    return moisture_pct, temperature

# Main Loop
connect_wifi()
client = MQTTClient(CLIENT_ID, MQTT_BROKER)
client.connect()

while True:
    try:
        moisture, temp = read_sensors()
        # Format payload as standard JSON string
        payload = '{"node_id": "%s", "moisture": %.2f, "temperature": %.2f}' % (CLIENT_ID, moisture, temp)
        
        client.publish(TOPIC, payload)
        print("Data Sent:", payload)
        time.sleep(60) # Sample every 1 minute
        
    except Exception as e:
        print("Error sending data, retrying...", e)
        time.sleep(10)
