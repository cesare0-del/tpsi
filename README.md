from threading import  Thread , Lock , RLock
from time import sleep
from random import uniform
token=Lock()#ordina le entrate e le uscite
class ThreadAuto(Thread):
    def __init__(self,nome):#init damettere solo se ce il nome
        super().__init__()
        self.nome=nome
    def run(self):
     with token:#ordina entrate e uscite
        print(f"{self.nome}) attraverso il ponte")#entri
        sleep(uniform(0.1,0.5))#tempo randomico tra 0.1 e 0.5
        print(f"{self.nome} esco dal ponte")#esci
        
listaAuto=[ThreadAuto("A1"), ThreadAuto("A2"), ThreadAuto("A3"), ThreadAuto("A4")]#auto

for i in listaAuto:#inizio
    i.start()

for i in listaAuto:#fine
    i.join()

print("tutte le auto sono passate")
