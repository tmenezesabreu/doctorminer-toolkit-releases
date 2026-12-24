# DoctorMinerFW 1.3.6-dm3.0.12

- Placas CVITEK: o agente e o proxy passam a subir sozinhos, no boot e na atualização ao vivo. Antes, nessas placas, a máquina minerava mas não aparecia no MOC até alguém subir o agente à mão.
- As outras controladoras (Amlogic, BeagleBone, Xilinx) não mudam de comportamento: só o número da versão.
- Leva o mesmo agente 0.9.13 e o mesmo dmproxy 0.2.7 da dm3.0.11, sem a carteira no firmware.
- Testada ao vivo numa S19j XP CVITEK: atualização sem reiniciar e depois de um reboot, minerando e aparecendo no MOC.
