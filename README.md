# Cinema Booking System Flowchart
 ```mermaid
 flowchart TD
    %% === START & ENTRY POINT ===
    START([START]) --> ACCESS[Access Website]
    ACCESS --> ROLE{Select User Type}

    %% === USER PATH ===
    ROLE -->|User| USER_LOGIN[Login / Register]
    USER_LOGIN --> USER_VERIFY{Verify Credentials?}
    USER_VERIFY -->|No| USER_ERROR[Error Message\nTry Again]
    USER_ERROR --> USER_LOGIN
    USER_VERIFY -->|Yes| HOME[View Home Dashboard]
    
    HOME --> BROWSE[Browse Movie List & Schedules]
    BROWSE --> SELECT_MOVIE[Select Movie Title]
    SELECT_MOVIE --> SELECT_TIME[Select Showtime]
    SELECT_TIME --> SEAT_MAP[Display Seat Layout]
    
    SEAT_MAP --> SELECT_SEAT[Select Seat]
    SELECT_SEAT --> SEAT_CHECK{Seat Available?}
    SEAT_CHECK -->|No| SEAT_ERROR[Seat Taken\nChoose Another]
    SEAT_ERROR --> SELECT_SEAT
    SEAT_CHECK -->|Yes| CONFIRM[Confirm Selection]
    
    CONFIRM --> PAYMENT[Proceed to Payment]
    PAYMENT --> SELECT_METHOD[Select Payment Method]
    SELECT_METHOD --> PROCESS_PAY[Process Payment]
    
    PROCESS_PAY --> PAY_STATUS{Payment Success?}
    PAY_STATUS -->|No| PAY_FAIL[Payment Failed\nTry Again / Cancel]
    PAY_FAIL --> PAYMENT
    PAY_STATUS -->|Yes| GENERATE_QR[Generate QR Code Ticket]
    GENERATE_QR --> SEND_TICKET[Send Digital Ticket]
    SEND_TICKET --> END_USER([END])

    %% === ADMIN PATH ===
    ROLE -->|Admin| ADMIN_LOGIN[Admin Login]
    ADMIN_LOGIN --> ADMIN_VERIFY{Verify Admin Code?}
    ADMIN_VERIFY -->|No| ADMIN_ERROR[Access Denied\nTry Again]
    ADMIN_ERROR --> ADMIN_LOGIN
    ADMIN_VERIFY -->|Yes| DASHBOARD[Admin Dashboard]
    
    DASHBOARD --> MNG_MOVIES[Manage Movies\nAdd / Edit / Delete]
    DASHBOARD --> MNG_SCHED[Manage Schedules\nSet Time / Date]
    DASHBOARD --> MNG_SEATS[Manage Seats\nUpdate Status]
    DASHBOARD --> REPORTS[Generate Reports\nSales / History]
    
    MNG_MOVIES --> LOGOUT_ADMIN[Logout]
    MNG_SCHED --> LOGOUT_ADMIN
    MNG_SEATS --> LOGOUT_ADMIN
    REPORTS --> LOGOUT_ADMIN
    LOGOUT_ADMIN --> END_ADMIN([END])

    %% === STYLING ===
    classDef startend fill:#f9f,stroke:#333,stroke-width:2px;
    classDef process fill:#9cf,stroke:#333,stroke-width:1px;
    classDef decision fill:#ffd700,stroke:#333,stroke-width:1px;
    classDef io fill:#lightgreen,stroke:#333,stroke-width:1px;

    class START,END_USER,END_ADMIN startend;
    class USER_LOGIN,HOME,BROWSE,SELECT_MOVIE,SELECT_TIME,SEAT_MAP,SELECT_SEAT,CONFIRM,PAYMENT,SELECT_METHOD,PROCESS_PAY,GENERATE_QR,SEND_TICKET,ADMIN_LOGIN,DASHBOARD,MNG_MOVIES,MNG_SCHED,MNG_SEATS,REPORTS,LOGOUT_ADMIN process;
    class ROLE,USER_VERIFY,SEAT_CHECK,PAY_STATUS,ADMIN_VERIFY decision;
    class USER_ERROR,SEAT_ERROR,PAY_FAIL,ADMIN_ERROR io;
