Driver (root, permanece rodando no terminal):

bash
sudo -E python3 "/home/leonardo/CascadeProjects/visat1161 driver/10moons-driver-vin1060plus/driver-visat1161.py"

Use VISAT1161_DEBUG=1 antes do comando se quiser logs extras.

Aplicativo de bandeja (outro terminal, usuário normal):

bash
python3 "/home/leonardo/CascadeProjects/visat1161 driver/10moons-driver-vin1060plus/tools/visat1161_tray.py"

Encerrar quando terminar:

bash
sudo pkill -f "driver-visat1161.py" && pkill -f "visat1161_tray.py"

A configuração continua no 
config-visat1161.yaml

; mudar mode.default para android e mode.auto_switch para false faz o driver respeitar o firmware atual sem enviar os relatórios de troca.



