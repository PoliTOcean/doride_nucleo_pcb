Pagine:

pinout e descrizionde dei pin: 51-58

clocks and startup 30-32
ext clocks 92-102

gpios 106-112

timers 38-49, 55-58



calcoli fatti per dimensionare le cose:

- *Condensatori di disaccoppiamento*

    - su VDD (vedi fig.9 pag.64): 
        > n x 100nF + 1 x 4.7uF, dove n nel nostro caso è 2 perchè ci sono due coppie di alimentazione, quindi dovremo mettere due da 100n e una da 4.7u.

        - uno andrà vicino al pin 1 e l'altro al 17 nel layout
            
    - su VDDA (vedi fig.9 pag.64): serve per alimentare ADCs, DACs, etc ma nel nostro package VDDA e VREF+ sono collegati internamente (vedi fig.5 pag.51) quindi basta mettere i condensatori (uno da 100n e uno da 1u) su VDDA    
                