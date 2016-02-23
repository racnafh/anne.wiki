# Entwicklerhandbuch


1. [Generelles](#generelles)    
2. [Design](#design)
3. [Resourcen](#resourcen)        
4. [Schwellenwertelement](#schwellenwertelement)    
5. [Single Layer Perzeptron](#slp)    
6. [Multi Layer Perzeptron](#mlp)    
7. [Radiale Basisfunktions Netze](#rbf)    
8. [Selbstorganisierende Karten](#som)    
9. [Lernende Vektorquantisierung](#lvq)    

#Generelles

A.N.N.E. wird mittels C# programmiert und ist derzeit auf das .Net-Framework 4.5.2 ausgelegt.

Innerhalb des Github-Ordners sind nur die Resourcen-Dateien, sowie die Quellcode-Dateien abzulegen um IDE-unabhängig zu bleiben.

#Design

Als UI-Elemente greift A.N.N.E. auf die Windows Presentation Foundation zurück und orientiert sich bei ihrer Anwendung an den UX Guidelines - Clean,Light,Open,Fast!!!

Zur Unterstützung einer stabilen und schnellen Oberfläche wird auf das MVVM-Pattern zurückgegriffen.

Das MainWindow bietet alle Grundlagen um für alle Themenbereiche als View zu fungieren, jedoch können auch eigenstängige Views implementiert werden.

Einzelne Themengebeiete benötigen deshalb nur ihr Model für die Datenstrukturen und ihr ViewModel für die Anbindung.
INotifyPropertyChanges müssen nicht separat implementiert werden sondern liegen in der ViewModelBase bereit.

#Resourcen

Innerhalb der Resourcen befinden sich sämtliche Bilddateien, welche als Static-Resources in den XAML-Code eingebunden sind.

Desweiteren befinden sich die CultureResources-Dateien in den Resourcen, mit den jeweiligen Strings der verschiedenen Sprachen, welche als Dynamic-Resources geladen werden können.

Für benutzerdefinierte Steuerelemente, Styles, etc. steht die Controls.xaml zur Verfügung

#Schwellenwertelement

Model | ViewModel | Model
--- | --- | ---
*Schwellenwertelement* | `SchwellenwertelementVM` | **Mainwindow**

#slp

(im Aufbau)

Model | ViewModel | Model
--- | --- | ---
*SLP* | `SLPVM` | **Mainwindow**
*OutputNeuron* |   |  
*InputNeuron* |   |  
*Fkt* |   | 
*Weight* |   |

#mlp

(im Aufbau)   

#rbf

(im Aufbau)   

#som

(im Aufbau)    

#lvq

(im Aufbau)    