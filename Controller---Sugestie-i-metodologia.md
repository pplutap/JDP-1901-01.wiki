**1. W ramach adnotacji pojedyńczego endpointu:**
   a) stosujemy skrócone adnotacje, tj:
       * dla metody POST @PostMapping
       * dla metody GET @GetMapping
       * dla metody PUT @PutMapping
       * dla metody DELETE @DeleteMapping
   b) w przypadku endpointów przyjmujących JSON w RequestBody nie dopisujemy w adnotacjach consume=JSON... (nadmiarowe)
   c) endpoint ma zwracać klasę DTO na zewnątrz 
   d) w przypadku gdy metoda ma operować na obiekcie encji, przekształcamy przyjęty DTO użytkownika w klasie mapper i      przekazujemy do klas servicowych

**2. Przejrzystość struktury pilków **
   Pracujmy na pakietach stworzony w klasie com.kodilla.ecommerce
       * CONTROLER - dla wszystkich klas Controller
       * DOMAIN - dla klas domain (Encje i DTO)  
       * MAPPER - dla klas mapper
       * REPOSITORY - dla klas repository
       * SERVICE - dla klas service (dwie ostatnie na danym etapie nie potrzebne nam są, zatem tylko stworzyłem puste pakiety)

**3. Praktyki dla kodu i sugestie mentorów**
    a) nie używamy w metodach klasy EntityManager na danym etapie
    b) nie dodajemy narazie wpisów do pliku propertis
    c) używamy Loomboka - ale z głową bez nadmiarowych metod
    d) Klasy DTO i Encje na tym etapie mają zawierać jedynie metody potrzebne do pracy w Controllerze testowym tj.    gettery
    e) aby można przejść do wykonania testów endpointów dobrze aby Controllery zwracały jakieś DTO 
    - w przypadku dodawania używamy "addSomething" - na obecnym poziomie metoda mogła by zwracac nowe DTO uwzględniając dane które podajemy wejściowo np:
     ( **podaje** json { 
                    "id" : "1",
                    "description" : "test"
                    }
       **dostaje** nowe DTO json {
                    "id" : "add - 1",
                    "description" : "add - test"
                    }
      )
     - w przypadku listy (liste obiektów DTO (wpisać na sztywno najlepiej),
     - w przypadku update, deleta, getid ( podobnie niech zwraca to co podajemy lub niech tworzy na podstawie tego co podajemy w zapytaniu do controllera)
      f) wstrzykiwanie poprzez argument jest poprawne, ale używamy wszyscy wstrzykiwań poprzez konstruktor
     
      Zamiast:
      @Autowired
      GroupController groupController;

      Robimy na przyszłość:
          private final GroupMapper groupMapper;
 
       @Autowired
       public GroupController(GroupMapper groupMapper) {
           this.groupMapper = groupMapper;
       }

      g) edytujemy kod o zbedne spacje i wciecia ;-) 

**4. Praca z Board Jira**
   a) Po zrobieniu, pobraniu, przekazaniu kazdy z nas odpowiednio przeklada zadanie
   b) Mentorzy jesli mają uwagi na etapie review, cofaja do etapu Queued i przypisują do kursanta, wracamy do pkt a)
   c) Mentorzy po review poprawnym przekazują do opcji DONE 

Proszę o sugestie jeśli o czyms zapomniałem lub nie widzialem jakieś sugestii mentorów.

   
