# Entwicklerhandbuch


1. [Generelles](#generelles)    
2. [Resourcen](#resourcen)    
3. [WPF](#wpf)    
4. [Schwellenwertelement](#schwellenwertelement)    
5. [Single Layer Perzeptron](#slp)    
6. [Multi Layer Perzeptron](#mlp)    
7. [Radiale Basisfunktions Netze](#rbf)    
8. [Selbstorganisierende Karten](#som)    
9. [Lernende Vektorquantisierung](#lvq)    

#Generelles

A.N.N.E. wird mittels C# programmiert und ist derzeit auf das .Net-Framework 4.5.2 ausgelegt.

Innerhalb des Github-Ordners sind nur die Resourcen-Dateien, sowie die Quellcode-Dateien abzulegen um IDE-unabhängig zu bleiben.

#Resourcen

Innerhalb der Resourcen befinden sich sämtliche Bilddateien, welche als Static-Resources in den XAML-Code eingebunden sind.

Desweiteren befinden sich die CultureResources-Dateien in den Resourcen, mit den jeweiligen Strings der verschiedenen Sprachen, welche als Dynamic-Resources geladen werden können.

Für benutzerdefinierte Steuerelemente, Styles, etc. steht die Controls.xaml zur Verfügung

#WPF