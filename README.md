# -2-
Прошу  помогите ускорить до максимума и добавить какие либо улучшения 

pfc.log("PERFECT SNIPER V10 - ZERO ERRORS GUARANTEED");

// === KOORDINATY (TOCHNIE) ===
var KUPIT = Point.get(1408, 379);
var PODTVERDFIT = Point.get(784, 506);
var KOORDINATY_TSENY = Point.get(1177, 381);
var GALOCHKA = Point.get(655, 314);
var OK = Point.get(820, 495);
var KRESTIK = Point.get(1516, 83);

// === TSVETA ===
int TSVET_TSENY = 17035;

// === SOSTOYANIE ===
int SCHETCHIK_POKUPOK = 0;
long VREMYA_POSLEDNEY_POKUPKI = 0;
int FAZA = 0; // 0=zhdu, 1=kupit, 2=podtverd1, 3=podtverd2, 4=galochka, 5=zaversheno
long VREMYA_FAZY = 0;

pfc.startScreenCapture(2);

while (!EXIT) {
    long TEKUSHCHEE_VREMYA = Time.getMillis();
    
    // === ETAP 1: MGNOVENYA PROVERKA TSENY ===
    int TSVET_TSENY_TEMP = pfc.getColor(KOORDINATY_TSENY);
    
    // === ETAP 2: STATE MACHINE - IDEALNAYA TOCHNOST ===
    
    switch(FAZA) {
        
        // FAZA 0: ZHDU SIGNALA
        case 0:
            if (TSVET_TSENY_TEMP == TSVET_TSENY && 
                (TEKUSHCHEE_VREMYA - VREMYA_POSLEDNEY_POKUPKI) >= 50) {
                pfc.log("SIGNAL! POKUPKA " + (++SCHETCHIK_POKUPOK));
                FAZA = 1;
                VREMYA_FAZY = TEKUSHCHEE_VREMYA;
            }
            break;
        
        // FAZA 1: KUPIT - TOCHNIE KLIKI
        case 1:
            if (TEKUSHCHEE_VREMYA - VREMYA_FAZY >= 2) {
                pfc.click(KUPIT);
                pfc.click(KUPIT);
                pfc.click(KUPIT);
                pfc.click(KUPIT);
                pfc.click(KUPIT);
                pfc.log("1. KUPIT - 5 KLIKKOV");
                FAZA = 2;
                VREMYA_FAZY = TEKUSHCHEE_VREMYA;
            }
            break;
        
        // FAZA 2: PERVOE PODTVERZHDENIE
        case 2:
            if (TEKUSHCHEE_VREMYA - VREMYA_FAZY >= 8) {
                pfc.click(PODTVERDFIT);
                pfc.click(PODTVERDFIT);
                pfc.click(PODTVERDFIT);
                pfc.click(PODTVERDFIT);
                pfc.click(PODTVERDFIT);
                pfc.log("2. PODTVERD 1 - 5 KLIKKOV");
                FAZA = 3;
                VREMYA_FAZY = TEKUSHCHEE_VREMYA;
            }
            break;
        
        // FAZA 3: VTOROE PODTVERZHDENIE
        case 3:
            if (TEKUSHCHEE_VREMYA - VREMYA_FAZY >= 8) {
                pfc.click(PODTVERDFIT);
                pfc.click(PODTVERDFIT);
                pfc.click(PODTVERDFIT);
                pfc.click(PODTVERDFIT);
                pfc.click(PODTVERDFIT);
                pfc.log("3. PODTVERD 2 - 5 KLIKKOV");
                FAZA = 4;
                VREMYA_FAZY = TEKUSHCHEE_VREMYA;
            }
            break;
        
        // FAZA 4: GALOCHKA - MAKSIMALNOE KOLICHESTVO
        case 4:
            if (TEKUSHCHEE_VREMYA - VREMYA_FAZY >= 8) {
                pfc.click(GALOCHKA);
                pfc.click(GALOCHKA);
                pfc.click(GALOCHKA);
                pfc.click(GALOCHKA);
                pfc.click(GALOCHKA);
                pfc.click(GALOCHKA);
                pfc.click(GALOCHKA);
                pfc.click(GALOCHKA);
                pfc.click(GALOCHKA);
                pfc.click(GALOCHKA);
                pfc.log("4. GALOCHKA - 10 KLIKKOV");
                FAZA = 5;
                VREMYA_FAZY = TEKUSHCHEE_VREMYA;
                VREMYA_POSLEDNEY_POKUPKI = TEKUSHCHEE_VREMYA;
            }
            break;
        
        // FAZA 5: ZAVERSHENIE
        case 5:
            if (TEKUSHCHEE_VREMYA - VREMYA_FAZY >= 20) {
                pfc.log("POKUPKA " + SCHETCHIK_POKUPOK + " USPESHNA");
                FAZA = 0;
            }
            break;
    }
    
    // === ETAP 3: AGGRESSIVNOE ZAKRYTIE OSHIBOK (PARALLELNO) ===
    int TSVET_KRESTIKA = pfc.getColor(KRESTIK);
    int TSVET_OK_TEMP = pfc.getColor(OK);
    
    // KRESTIK
    if (TSVET_KRESTIKA > 5500000 && TSVET_KRESTIKA < 7000000) {
        for (int i = 0; i < 5; i++) {
            pfc.click(KRESTIK);
        }
    }
    
    // OK
    if (TSVET_OK_TEMP > 9000000 && TSVET_OK_TEMP < 10500000) {
        for (int i = 0; i < 5; i++) {
            pfc.click(OK);
        }
    }
}
