# ex
hi

-----SELENIUM TEST CASES-----

<!DOCTYPE html>
<html>
<head>
  <title>Simple Calculator</title>
  <style>
    body { display: flex; justify-content: center; align-items: center; height: 100vh; background: #f4f4f4; }
    .calc { background: #fff; padding: 20px; border-radius: 10px; }
    input { width: 95%; height: 40px; text-align: right; margin-bottom: 10px; font-size: 1.2em; }
    button { width: 22%; height: 45px; margin: 2px; font-size: 1.1em; }
    .wide { width: 47%; }
    .op { background: #d4edda; }
    .eq { background: #76c7c0; color: #fff; }
  </style>
</head>
<body>
  <div class="calc">
    <input type="text" id="display" readonly><br>
    <button onclick="clr()">C</button>
    <button onclick="del()">←</button>
    <button class="op" onclick="add('/')">/</button>
    <button class="op" onclick="add('*')">*</button><br>

    <button onclick="add('7')">7</button>
    <button onclick="add('8')">8</button>
    <button onclick="add('9')">9</button>
    <button class="op" onclick="add('-')">-</button><br>

    <button onclick="add('4')">4</button>
    <button onclick="add('5')">5</button>
    <button onclick="add('6')">6</button>
    <button class="op" onclick="add('+')">+</button><br>

    <button onclick="add('1')">1</button>
    <button onclick="add('2')">2</button>
    <button onclick="add('3')">3</button>
    <button class="eq wide" onclick="res()">=</button><br>

    <button class="wide" onclick="add('0')">0</button>
    <button onclick="add('.')">.</button>
  </div>

  <script>
    let d = document.getElementById('display');
    function add(v) { d.value += v; }
    function clr()  { d.value = ''; }
    function del()  { d.value = d.value.slice(0, -1); }
    function res()  {
      try { d.value = eval(d.value); }
      catch (e) { d.value = 'Error'; }
    }
  </script>
</body>
</html>


---SELENIUM 2----
import time
from selenium import webdriver
from selenium.webdriver.edge.service import Service
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

print("Test Execution Started")

options = webdriver.EdgeOptions()
options.add_argument('--ignore-certificate-errors')
options.add_argument('--start-maximized')

service = Service("D:\\DEVOPS LAB\\Exp 12\\msedgedriver.exe")
driver = webdriver.Edge(service=service, options=options)

driver.get("http://localhost:8082/EventRegistrationForm.html")
print("Navigating to the form...")

wait = WebDriverWait(driver, 10)
wait.until(EC.presence_of_element_located((By.ID, "firstName")))

fields = {
    "firstName": "testuser",
    "lastName": "Test",
    "email": "testuser@example.com",
    "phNo": "1234567890"
}

for field_id, value in fields.items():
    driver.find_element(By.ID, field_id).send_keys(value)
    time.sleep(1)

driver.find_element(By.XPATH, "//button[@type='submit']").click()

msg = "Thank You For Registering :)"
wait.until(EC.text_to_be_present_in_element((By.TAG_NAME, "body"), msg))

if msg in driver.page_source:
    print("Test Passed!")
else:
    print("Test Failed!")

driver.quit()
print("Test Execution completed successfully")
