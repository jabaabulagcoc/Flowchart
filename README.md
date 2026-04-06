# Cinema Booking System Flowchart
 ```mermaid
flowchart TD
    classDef startend fill:#f9f,stroke:#333,stroke-width:2px;
    classDef process fill:#9cf,stroke:#333,stroke-width:1px;
    classDef decision fill:#ffd700,stroke:#333,stroke-width:1px;
    classDef io fill:#lightgreen,stroke:#333,stroke-width:1px;

    START([START]) --> ACCESS[Access Website]
    ACCESS --> ROLE{Select User Type}

    %% USER FLOW
    ROLE -->|User| USER_LOGIN[Login / Register]
    USER_LOGIN --> USER_VERIFY{Verify Credentials?}
    USER_VERIFY -->|No| USER_ERROR[Invalid Details\nTry Again]
    USER_ERROR --> USER_LOGIN
    USER_VERIFY -->|Yes| HOME[View Home Dashboard]
    
    HOME --> BROWSE[Browse Movie List & Schedules]
    BROWSE --> SELECT_MOVIE[Select Movie Title]
    SELECT_MOVIE --> SELECT_TIME[Select Showtime]
    SELECT_TIME --> SEAT_MAP[Display Seat Layout]
    
    SEAT_MAP --> SELECT_SEAT[Choose Seat]
    SELECT_SEAT --> SEAT_CHECK{Seat Available?}
    SEAT_CHECK -->|No| SEAT_TAKEN[Seat Taken\nChoose Another]
    SEAT_TAKEN --> SELECT_SEAT
    SEAT_CHECK -->|Yes| CONFIRM[Confirm Selection]
    
    CONFIRM --> PAYMENT[Proceed to Payment]
    PAYMENT --> SELECT_METHOD[Select Payment Method]
    SELECT_METHOD --> PROCESS_PAY[Process Payment]
    
    PROCESS_PAY --> PAY_STATUS{Payment Success?}
    PAY_STATUS -->|No| PAY_FAIL[Payment Failed\nRetry or Cancel]
    PAY_FAIL --> PAYMENT
    PAY_STATUS -->|Yes| GENERATE_QR[Generate QR Code Ticket]
    GENERATE_QR --> SEND_TICKET[Send Digital Ticket]
    SEND_TICKET --> END_USER([END])

    %% ADMIN FLOW
    ROLE -->|Admin| ADMIN_LOGIN[Admin Login]
    ADMIN_LOGIN --> ADMIN_VERIFY{Verify Admin Code?}
    ADMIN_VERIFY -->|No| ADMIN_ERROR[Access Denied\nTry Again]
    ADMIN_ERROR --> ADMIN_LOGIN
    ADMIN_VERIFY -->|Yes| DASHBOARD[Admin Dashboard]
    
    DASHBOARD --> MNG_MOVIES[Manage Movies\nAdd / Edit / Delete]
    DASHBOARD --> MNG_SCHED[Manage Schedules\nTime / Date]
    DASHBOARD --> MNG_SEATS[Manage Seats\nUpdate Status]
    DASHBOARD --> REPORTS[Generate Reports\nSales / History]
    
    MNG_MOVIES --> LOGOUT[Logout]
    MNG_SCHED --> LOGOUT
    MNG_SEATS --> LOGOUT
    REPORTS --> LOGOUT
    LOGOUT --> END_ADMIN([END])

    class START,END_USER,END_ADMIN startend;
    class USER_LOGIN,HOME,BROWSE,SELECT_MOVIE,SELECT_TIME,SEAT_MAP,SELECT_SEAT,CONFIRM,PAYMENT,SELECT_METHOD,PROCESS_PAY,GENERATE_QR,SEND_TICKET,ADMIN_LOGIN,DASHBOARD,MNG_MOVIES,MNG_SCHED,MNG_SEATS,REPORTS,LOGOUT process;
    class ROLE,USER_VERIFY,SEAT_CHECK,PAY_STATUS,ADMIN_VERIFY decision;
    class USER_ERROR,SEAT_TAKEN,PAY_FAIL,ADMIN_ERROR io;
