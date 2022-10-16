
import pyautogui
import time
import pyperclip

i = 0
while(i < 3):
    print(pyautogui.position())
    i= i + 1
pyautogui.moveTo(2278, 774, 0.2)
pyautogui.click()

time.sleep(0.5)
pyperclip.copy("전제후 병@신새끼")
pyautogui.hotkey("ctrl","v")
time.sleep(0.5)

pyautogui.write(["enter"])
time.sleep(1)

start_x= 992
start_y=220
end_x=1656
end_y = 635