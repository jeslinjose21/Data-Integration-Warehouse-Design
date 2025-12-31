# Data-Integration-Warehouse-Design
This project focuses on designing and implementing a data warehouse for analytics. A star-schema model was created with well-defined fact and dimension tables. ETL pipelines were developed to integrate, transform, and load data from multiple sources, including cloud storage, using SQL and data modelling best practices.

----Sorce table 

-- Passenger Table
CREATE TABLE sc_Passenger (
    PassengerID    INT PRIMARY KEY,
    Name           VARCHAR2(100),
    Contact        VARCHAR2(50),
    Email          VARCHAR2(100) UNIQUE
);

-- Route Table
CREATE TABLE sc_Route (
    RouteID        INT PRIMARY KEY,
    StartPoint     VARCHAR2(100),
    EndPoint       VARCHAR2(100),
    Distance       DECIMAL(6,2)
);

-- Station Table
CREATE TABLE sc_Station (
    StationID      INT PRIMARY KEY,
    Name           VARCHAR2(100),
    Location       VARCHAR2(100)
);

-- Vehicle Table
CREATE TABLE sc_Vehicle (
    VehicleID      INT PRIMARY KEY,
    PlateNo        VARCHAR2(50) UNIQUE,
    Capacity       INT
);

-- Staff Table
CREATE TABLE sc_Staff (
    StaffID        INT PRIMARY KEY,
    Name           VARCHAR2(100),
    Role           VARCHAR2(50)
);

-- Bus Subclass
CREATE TABLE sc_Bus (
    VehicleID      INT PRIMARY KEY,
    BusType        VARCHAR2(50),
    CONSTRAINT fk_bus_vehicle FOREIGN KEY (VehicleID) REFERENCES Vehicle(VehicleID)
);

-- Train Subclass
CREATE TABLE sc_Train (
    VehicleID      INT PRIMARY KEY,
    CarriageCount  INT,
    TrainType      VARCHAR2(50),
    CONSTRAINT fk_train_vehicle FOREIGN KEY (VehicleID) REFERENCES Vehicle(VehicleID)
);

-- Driver Subclass
CREATE TABLE sc_Driver (
    StaffID        INT PRIMARY KEY,
    CONSTRAINT fk_driver_staff FOREIGN KEY (StaffID) REFERENCES Staff(StaffID)
);

-- Conductor Subclass
CREATE TABLE sc_Conductor (
    StaffID        INT PRIMARY KEY,
    CONSTRAINT fk_conductor_staff FOREIGN KEY (StaffID) REFERENCES Staff(StaffID)
);

-- Trip Transaction Class
CREATE TABLE sc_Trip (
    TripID         INT PRIMARY KEY,
    TripDate       DATE,
    DepartureTime  TIMESTAMP,
    ArrivalTime    TIMESTAMP,
    SeatNo         INT,
    Status         VARCHAR2(50),
    RouteID        INT NOT NULL,
    VehicleID      INT NOT NULL,
    DriverID       INT NOT NULL,
    CONSTRAINT fk_trip_route FOREIGN KEY (RouteID) REFERENCES Route(RouteID),
    CONSTRAINT fk_trip_vehicle FOREIGN KEY (VehicleID) REFERENCES Vehicle(VehicleID),
    CONSTRAINT fk_trip_driver FOREIGN KEY (DriverID) REFERENCES Driver(StaffID)
);

-- Ticket Table
CREATE TABLE sc_Ticket (
    TicketID       INT PRIMARY KEY,
    Type           VARCHAR2(50),
    Price          DECIMAL(10,2),
    IssueDate      DATE,
    PassengerID    INT NOT NULL,
    TripID         INT NOT NULL,
    CONSTRAINT fk_ticket_passenger FOREIGN KEY (PassengerID) REFERENCES Passenger(PassengerID),
    CONSTRAINT fk_ticket_trip FOREIGN KEY (TripID) REFERENCES Trip(TripID)
);

-- Payment Table
CREATE TABLE sc_Payment (
    PaymentID      INT PRIMARY KEY,
    Amount         DECIMAL(10,2),
    Method         VARCHAR2(50),
    PayDate        DATE,
    TicketID       INT UNIQUE NOT NULL,
    CONSTRAINT fk_payment_ticket FOREIGN KEY (TicketID) REFERENCES Ticket(TicketID)
);

-- RouteStation Association Class
CREATE TABLE sc_RouteStation (
    RouteID        INT,
    StationID      INT,
    PRIMARY KEY (RouteID, StationID),
    CONSTRAINT fk_rs_route FOREIGN KEY (RouteID) REFERENCES Route(RouteID),
    CONSTRAINT fk_rs_station FOREIGN KEY (StationID) REFERENCES Station(StationID)
);

-- PassengerTrip Association Class
CREATE TABLE sc_PassengerTrip (
    PassengerID    INT,
    TripID         INT,
    PRIMARY KEY (PassengerID, TripID),
    CONSTRAINT fk_pt_passenger FOREIGN KEY (PassengerID) REFERENCES Passenger(PassengerID),
    CONSTRAINT fk_pt_trip FOREIGN KEY (TripID) REFERENCES Trip(TripID)
);

-- View: PassengerBookings
CREATE VIEW sc_PassengerBookings AS
SELECT p.Name AS PassengerName,
       t.Type AS TicketType,
       t.Price,
       tr.TripDate,
       v.PlateNo,
       s.Name AS DriverName
FROM Passenger p
JOIN Ticket t ON p.PassengerID = t.PassengerID
JOIN Trip tr ON t.TripID = tr.TripID
JOIN Vehicle v ON tr.VehicleID = v.VehicleID
JOIN Staff s ON tr.DriverID = s.StaffID;



-- Passengers
INSERT INTO sc_Passenger VALUES (101, 'Delna John', '0452783638', 'delna22@gmail.com');
INSERT INTO sc_Passenger VALUES (102, 'Jeslin Jose', '0468256378', 'jeslin23@gmail.com');

-- Routes
INSERT INTO sc_Route VALUES (201, 'Central Station', 'North Station', 15.5);
INSERT INTO sc_Route VALUES (202, 'East End', 'West End', 20.0);

-- Stations
INSERT INTO sc_Station VALUES (301, 'Central Station', 'City Centre');
INSERT INTO sc_Station VALUES (302, 'North Station', 'North District');
INSERT INTO sc_Station VALUES (303, 'West End', 'Westside');

-- Vehicles
INSERT INTO sc_Vehicle VALUES (401, 'KL3839', 50);
INSERT INTO sc_Vehicle VALUES (402, 'KL4876', 200);

-- Staff
INSERT INTO sc_Staff VALUES (501, 'William Jones', 'Driver');
INSERT INTO sc_Staff VALUES (502, 'Sarah harry', 'Conductor');

-- Bus and Train
INSERT INTO sc_Bus VALUES (401, 'Express');
INSERT INTO sc_Train VALUES (402, 10, 'Local');

-- Driver and Conductor
INSERT INTO sc_Driver VALUES (501);
INSERT INTO sc_Conductor VALUES (502);

-- Trip
INSERT INTO sc_trip VALUES (
    601, DATE '2025-09-01',
    TIMESTAMP '2025-09-01 08:00:00',
    TIMESTAMP '2025-09-01 09:00:00',
    45, 'Scheduled', 201, 401, 501
);

INSERT INTO sc_Trip VALUES (
    600, 
    DATE '2025-09-10', 
    TIMESTAMP '2025-09-10 10:00:00', 
    TIMESTAMP '2025-09-10 11:00:00', 
    60, 
    'Completed', 
    202,  
    402,  
    501  
);

-- Tickets
INSERT INTO sc_Ticket VALUES (701, 'Single', 3.50, DATE '2025-09-01', 101, 601);
INSERT INTO sc_Ticket VALUES (702, 'Return', 6.00, DATE '2025-09-01', 102, 601);
INSERT INTO sc_Ticket VALUES (703, 'Return', 5.00, DATE '2025-09-10', 102, 600);

-- Payments
INSERT INTO sc_Payment VALUES (801, 3.50, 'Card', DATE '2025-09-01', 701);
INSERT INTO sc_Payment VALUES (802, 6.00, 'Cash', DATE '2025-09-01', 702);
INSERT INTO sc_Payment VALUES (803, 5.00, 'Cash', DATE '2025-09-10', 703);
-- RouteStations
INSERT INTO sc_RouteStation VALUES (201, 301);
INSERT INTO sc_RouteStation VALUES (201, 302);
INSERT INTO sc_RouteStation VALUES (202, 301);
INSERT INTO sc_RouteStation VALUES (202, 303);

-- PassengerTrips
INSERT INTO sc_PassengerTrip VALUES (101, 601);
INSERT INTO sc_PassengerTrip VALUES (102, 601);


---- Source table required for warehouse creation
SELECT * FROM sc_Passenger;
SELECT * FROM sc_Route;
SELECT * FROM sc_Station;
SELECT * FROM sc_Vehicle;
SELECT * FROM sc_Staff;
SELECT * FROM sc_Bus;
SELECT * FROM sc_Train;
SELECT * FROM sc_Driver;
SELECT * FROM sc_Trip;
SELECT * FROM sc_Ticket;
SELECT * FROM sc_Payment;




---Task 3. Create warehouse tables and sample data  
----warehouse table creation

CREATE TABLE wh_d_date(
  date_key     NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
  full_date    DATE NOT NULL UNIQUE,
  day_of_month NUMBER NOT NULL,
  month_num    NUMBER NOT NULL,
  month_name   VARCHAR2(12) NOT NULL,
  year_num     NUMBER NOT NULL,
  is_weekend   CHAR(1) CHECK (is_weekend IN ('Y','N'))
);

CREATE TABLE wh_d_route(
  route_key    NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
  route_id_bk  NUMBER UNIQUE,
  start_point  VARCHAR2(100),
  end_point    VARCHAR2(100),
  distance_km  NUMBER(8,2)
);

CREATE TABLE wh_d_vehicle(
  vehicle_key     NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
  vehicle_id_bk   NUMBER UNIQUE,
  plate_no        VARCHAR2(50),
  capacity        NUMBER,
  vehicle_type    VARCHAR2(10),     
  bus_type        VARCHAR2(50),
  carriage_count  NUMBER,
  train_type      VARCHAR2(50)
);

CREATE TABLE wh_d_driver(
  driver_key   NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
  driver_id_bk NUMBER UNIQUE,
  driver_name  VARCHAR2(100)
);

CREATE TABLE wh_d_passenger(
  passenger_key  NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
  passenger_id_bk NUMBER UNIQUE,
  name           VARCHAR2(100),
  email          VARCHAR2(120),
  contact        VARCHAR2(60)
);

CREATE TABLE wh_d_ticket_type(
  ticket_type_key  NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
  ticket_type_name VARCHAR2(60) UNIQUE
);

CREATE TABLE wh_d_location(
  location_key NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
  city         VARCHAR2(100),
  region       VARCHAR2(100),
  state        VARCHAR2(100),
  CONSTRAINT uq_wh_location UNIQUE(city, region, state)
);

CREATE TABLE wh_d_station(
  station_key    NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
  station_id_bk  NUMBER UNIQUE,
  station_name   VARCHAR2(120),
  location_key   NUMBER REFERENCES wh_d_location(location_key)
);



---STAR-1 FACT TABLE----
CREATE TABLE wh_fact_ticket(
  ticket_id_bk      NUMBER PRIMARY KEY,          
  issue_date_key    NUMBER NOT NULL REFERENCES wh_d_date(date_key),
  trip_date_key     NUMBER NOT NULL REFERENCES wh_d_date(date_key),
  pay_date_key      NUMBER     REFERENCES wh_d_date(date_key),
  route_key         NUMBER NOT NULL REFERENCES wh_d_route(route_key),
  vehicle_key       NUMBER NOT NULL REFERENCES wh_d_vehicle(vehicle_key),
  driver_key        NUMBER NOT NULL REFERENCES wh_d_driver(driver_key),
  passenger_key     NUMBER     REFERENCES wh_d_passenger(passenger_key),
  ticket_type_key   NUMBER NOT NULL REFERENCES wh_d_ticket_type(ticket_type_key),
  ticket_price        NUMBER(12,2) NOT NULL,
  amount_paid         NUMBER(12,2),
  payment_delay_days  NUMBER
);
CREATE INDEX ix_fact_table_trip_date ON wh_fact_table_ticket(trip_date_key);
CREATE INDEX ix_fact_table_route     ON wh_fact_table_ticket(route_key);
CREATE INDEX ix_wh_fact_ticket_issue     ON wh_fact_ticket(issue_date_key);

---STAR-2 SUMMARY FACT--
CREATE TABLE wh_f_route_day(
  date_key    NUMBER NOT NULL REFERENCES wh_d_date(date_key),
  route_key   NUMBER NOT NULL REFERENCES wh_d_route(route_key),
  tickets_issued NUMBER,
  total_revenue  NUMBER(14,2),
  total_paid     NUMBER(14,2),
  avg_fare       NUMBER(12,2),
  trips_run      NUMBER,
  sum_capacity   NUMBER,
  load_factor    NUMBER,
  CONSTRAINT pk_wh_f_route_day PRIMARY KEY(date_key, route_key)
);


---sample data creation and task 4(a)- Initial Load – From Operational Database to Warehouse

-- Dates
INSERT INTO wh_d_date (full_date, day_of_month, month_num, month_name, year_num, is_weekend)
SELECT d,
       EXTRACT(DAY FROM d),
       EXTRACT(MONTH FROM d),
       TO_CHAR(d,'MON','NLS_DATE_LANGUAGE=ENGLISH'),
       EXTRACT(YEAR FROM d),
       CASE WHEN TO_CHAR(d,'DY','NLS_DATE_LANGUAGE=ENGLISH') IN ('SAT','SUN') THEN 'Y' ELSE 'N' END
FROM (
  SELECT DISTINCT issuedate d FROM sc_ticket
  UNION SELECT DISTINCT tripdate  FROM sc_trip
  UNION SELECT DISTINCT paydate   FROM sc_payment
);



-- Route
INSERT INTO wh_d_route (route_id_bk, start_point, end_point, distance_km)
SELECT routeid, startpoint, endpoint, distance FROM sc_route;

-- Vehicle 
INSERT INTO wh_d_vehicle (vehicle_id_bk, plate_no, capacity, vehicle_type, bus_type, carriage_count, train_type)
SELECT v.vehicleid, v.plateno, v.capacity,
       CASE WHEN b.vehicleid IS NOT NULL THEN 'Bus'
            WHEN t.vehicleid IS NOT NULL THEN 'Train'
            ELSE 'Unknown' END,
       b.bustype, t.carriagecount, t.traintype
FROM sc_vehicle v
LEFT JOIN sc_bus   b ON b.vehicleid = v.vehicleid
LEFT JOIN sc_train t ON t.vehicleid = v.vehicleid;


-- Passenger
INSERT INTO wh_d_passenger (passenger_id_bk, name, email, contact)
SELECT passengerid, name, email, contact FROM sc_passenger;

-- Driver
INSERT INTO wh_d_driver (driver_id_bk, driver_name)
SELECT s.staffid, s.name
FROM sc_staff s JOIN sc_driver d ON d.staffid = s.staffid;


-- Ticket type
INSERT INTO wh_d_ticket_type (ticket_type_name)
SELECT DISTINCT type FROM sc_ticket;

---Locatioon
INSERT INTO wh_d_location (city, region, state)
SELECT 
  CASE 
    WHEN location LIKE '%City%' THEN 'Central'
    WHEN location LIKE '%North%' THEN 'North'
    WHEN location LIKE '%West%' THEN 'West'
    ELSE 'Unknown'
  END AS city,
  location AS region,
  'SA' AS state
FROM sc_station
GROUP BY location;

----station
INSERT INTO wh_d_station (station_id_bk, station_name, location_key)
SELECT s.stationid, s.name, l.location_key
FROM   sc_station s
JOIN   wh_d_location l
  ON   l.region = s.location;


-- Fact (ticket grain)
INSERT INTO wh_fact_ticket (
  ticket_id_bk, issue_date_key, trip_date_key, pay_date_key,
  route_key, vehicle_key, driver_key, passenger_key, ticket_type_key,
  ticket_price, amount_paid, payment_delay_days
)
SELECT
  t.ticketid,
  did.date_key,
  dtd.date_key,
  dpd.date_key,
  dr.route_key,
  dv.vehicle_key,
  dd.driver_key,
  dp.passenger_key,
  dtt.ticket_type_key,
  t.price,
  NVL(p.amount,0),
  CASE WHEN p.paydate IS NULL THEN NULL ELSE (p.paydate - t.issuedate) END
FROM sc_ticket t
JOIN sc_trip tr            ON tr.tripid = t.tripid
JOIN wh_d_route    dr      ON dr.route_id_bk  = tr.routeid
JOIN wh_d_vehicle  dv      ON dv.vehicle_id_bk= tr.vehicleid
JOIN wh_d_driver   dd      ON dd.driver_id_bk = tr.driverid
JOIN wh_d_passenger dp     ON dp.passenger_id_bk = t.passengerid
JOIN wh_d_ticket_type dtt  ON dtt.ticket_type_name = t.type
JOIN wh_d_date did         ON did.full_date = t.issuedate
JOIN wh_d_date dtd         ON dtd.full_date = tr.tripdate
LEFT JOIN sc_payment p     ON p.ticketid = t.ticketid
LEFT JOIN wh_d_date dpd    ON dpd.full_date = p.paydate;
COMMIT;

SELECT * FROM wh_d_date;
SELECT * FROM wh_d_route;
SELECT * FROM wh_d_vehicle;
SELECT * FROM wh_d_passenger;
SELECT * FROM wh_d_driver;
SELECT * FROM wh_d_ticket_type;
SELECT * FROM wh_d_station;
SELECT * FROM wh_d_location;
SELECT * FROM wh_fact_ticket;


-----task (3) remaining-Primary Key Uniqueness
SELECT route_key, route_id_bk, start_point, end_point, distance_km
FROM wh_d_route
ORDER BY route_key
FETCH FIRST 5 ROWS ONLY;

-- Duplicate check (should return no rows)
SELECT route_id_bk, COUNT(*) AS cnt
FROM wh_d_route
GROUP BY route_id_bk
HAVING COUNT(*) > 1;


-- wh_fact_ticket PK uniqueness
SELECT ticket_id_bk, COUNT(*) cnt
FROM wh_fact_ticket
GROUP BY ticket_id_bk
HAVING COUNT(*) > 1;  

SELECT route_key, COUNT(*) AS ticket_cnt
FROM wh_fact_ticket
GROUP BY route_key
HAVING COUNT(*) > 1
ORDER BY ticket_cnt DESC
FETCH FIRST 1 ROW ONLY;


---Foreign Key Multiplicity

SELECT ticket_id_bk, route_key, trip_date_key, issue_date_key, ticket_type_key,
       ticket_price, amount_paid, payment_delay_days
FROM wh_fact_ticket
WHERE route_key = (
  SELECT route_key FROM (
    SELECT route_key, COUNT(*) c
    FROM wh_fact_ticket
    GROUP BY route_key
    HAVING COUNT(*) > 1
    ORDER BY c DESC
  )
  WHERE ROWNUM = 1
)
ORDER BY ticket_id_bk
FETCH FIRST 10 ROWS ONLY;

---Correct Links (Star-1)

SELECT
  f.ticket_id_bk,
  d_trip.full_date    AS trip_date,
  d_issue.full_date   AS issue_date,
  d_pay.full_date     AS pay_date,
  r.start_point || ' → ' || r.end_point AS route_name,
  v.plate_no          AS vehicle,
  v.vehicle_type,
  dr.driver_name,
  p.name              AS passenger_name,
  tt.ticket_type_name,
  f.ticket_price,
  f.amount_paid
FROM wh_fact_ticket f
JOIN wh_d_date d_trip     ON d_trip.date_key     = f.trip_date_key
JOIN wh_d_date d_issue    ON d_issue.date_key    = f.issue_date_key
LEFT JOIN wh_d_date d_pay ON d_pay.date_key      = f.pay_date_key
JOIN wh_d_route r         ON r.route_key         = f.route_key
JOIN wh_d_vehicle v       ON v.vehicle_key       = f.vehicle_key
JOIN wh_d_driver dr       ON dr.driver_key       = f.driver_key
LEFT JOIN wh_d_passenger p ON p.passenger_key    = f.passenger_key
JOIN wh_d_ticket_type tt  ON tt.ticket_type_key  = f.ticket_type_key
ORDER BY f.ticket_id_bk
FETCH FIRST 10 ROWS ONLY;

----Derivation Between Star-1 and Star-2
INSERT INTO wh_f_route_day (
  date_key, route_key,
  tickets_issued, total_revenue, total_paid, avg_fare,
  trips_run, sum_capacity, load_factor
)
WITH ticket_agg AS (
    SELECT
    ft.trip_date_key AS date_key,
    ft.route_key,
    COUNT(*)                       AS tickets_issued,
    SUM(ft.ticket_price)           AS total_revenue,     
    SUM(NVL(ft.amount_paid,0))     AS total_paid,        
    ROUND(SUM(ft.ticket_price)/NULLIF(COUNT(*),0), 2) AS avg_fare
  FROM wh_fact_ticket ft
  GROUP BY ft.trip_date_key, ft.route_key
),
trip_agg AS (
  
  SELECT
    d.date_key,
    r.route_key,
    COUNT(*)                 AS trips_run,
    SUM(NVL(v.capacity,0))   AS sum_capacity
  FROM sc_trip t
  JOIN wh_d_date    d ON d.full_date     = t.tripdate
  JOIN wh_d_route   r ON r.route_id_bk   = t.routeid
  JOIN wh_d_vehicle v ON v.vehicle_id_bk = t.vehicleid
  GROUP BY d.date_key, r.route_key
)
SELECT
  COALESCE(ta.date_key, tr.date_key)  AS date_key,
  COALESCE(ta.route_key, tr.route_key) AS route_key,
  NVL(ta.tickets_issued, 0)           AS tickets_issued,
  NVL(ta.total_revenue, 0)            AS total_revenue,
  NVL(ta.total_paid, 0)               AS total_paid,
  NVL(ta.avg_fare, 0)                 AS avg_fare,
  NVL(tr.trips_run, 0)                AS trips_run,
  NVL(tr.sum_capacity, 0)             AS sum_capacity,
  CASE WHEN NVL(tr.sum_capacity,0) = 0 THEN NULL
       ELSE ROUND(NVL(ta.tickets_issued,0) / tr.sum_capacity, 4) END AS load_factor
FROM ticket_agg ta
FULL OUTER JOIN trip_agg tr
  ON tr.date_key = ta.date_key AND tr.route_key = ta.route_key;

COMMIT;


WITH pick AS (
  SELECT date_key, route_key
  FROM wh_f_route_day
  ORDER BY date_key, route_key
  FETCH FIRST 1 ROW ONLY
),
f AS (  
  SELECT ft.trip_date_key AS date_key,
         ft.route_key,
         COUNT(*)                           AS tickets_issued,
         SUM(ft.ticket_price)               AS total_revenue,
         SUM(NVL(ft.amount_paid,0))         AS total_paid,
         ROUND(SUM(ft.ticket_price)/NULLIF(COUNT(*),0),2) AS avg_fare
  FROM wh_fact_ticket ft
  JOIN pick p ON p.date_key = ft.trip_date_key AND p.route_key = ft.route_key
  GROUP BY ft.trip_date_key, ft.route_key
),
t AS (  -- recompute trips & capacity from source trips
  SELECT d.date_key,
         r.route_key,
         COUNT(*)               AS trips_run,
         SUM(NVL(v.capacity,0)) AS sum_capacity
  FROM sc_trip s
  JOIN wh_d_date    d ON d.full_date     = s.tripdate
  JOIN wh_d_route   r ON r.route_id_bk   = s.routeid
  JOIN wh_d_vehicle v ON v.vehicle_id_bk = s.vehicleid
  JOIN pick p ON p.date_key = d.date_key AND p.route_key = r.route_key
  GROUP BY d.date_key, r.route_key
)
SELECT
  rd.date_key, rd.route_key,
  -- Stored Star-2 values
  rd.tickets_issued AS star2_tickets,
  rd.total_revenue  AS star2_revenue,
  rd.total_paid     AS star2_paid,
  rd.avg_fare       AS star2_avg_fare,
  rd.trips_run      AS star2_trips,
  rd.sum_capacity   AS star2_capacity,
  rd.load_factor    AS star2_load_factor,
  -- Recomputed values
  f.tickets_issued  AS recompute_tickets,
  f.total_revenue   AS recompute_revenue,
  f.total_paid      AS recompute_paid,
  f.avg_fare        AS recompute_avg_fare,
  t.trips_run       AS recompute_trips,
  t.sum_capacity    AS recompute_capacity,
  ROUND(f.tickets_issued/NULLIF(t.sum_capacity,0),4) AS recompute_load_factor
FROM wh_f_route_day rd
JOIN pick p ON p.date_key = rd.date_key AND p.route_key = rd.route_key
LEFT JOIN f ON f.date_key = rd.date_key AND f.route_key = rd.route_key
LEFT JOIN t ON t.date_key = rd.date_key AND t.route_key = rd.route_key;

SELECT * FROM wh_f_route_day;



---task 4(b) Incremental / Maintenance Updates – During Warehouse Operation
-- DATE: add any new dates
MERGE INTO wh_d_date d
USING (
  SELECT DISTINCT issuedate AS d FROM sc_ticket
  UNION SELECT DISTINCT tripdate FROM sc_trip
  UNION SELECT DISTINCT paydate  FROM sc_payment
) s
ON (d.full_date = s.d)
WHEN NOT MATCHED THEN INSERT (full_date, day_of_month, month_num, month_name, year_num, is_weekend)
VALUES (
  s.d,
  EXTRACT(DAY   FROM s.d),
  EXTRACT(MONTH FROM s.d),
  TO_CHAR(s.d,'MON','NLS_DATE_LANGUAGE=ENGLISH'),
  EXTRACT(YEAR  FROM s.d),
  CASE WHEN TO_CHAR(s.d,'DY','NLS_DATE_LANGUAGE=ENGLISH') IN ('SAT','SUN') THEN 'Y' ELSE 'N' END
);

-- ROUTE
MERGE INTO wh_d_route d
USING (SELECT * FROM sc_route) s
ON (d.route_id_bk = s.routeid)
WHEN MATCHED THEN UPDATE SET
  d.start_point = s.startpoint,
  d.end_point   = s.endpoint,
  d.distance_km = s.distance
WHEN NOT MATCHED THEN INSERT (route_id_bk, start_point, end_point, distance_km)
VALUES (s.routeid, s.startpoint, s.endpoint, s.distance);

-- VEHICLE
MERGE INTO wh_d_vehicle d
USING (
  SELECT v.vehicleid, v.plateno, v.capacity,
         CASE WHEN b.vehicleid IS NOT NULL THEN 'Bus'
              WHEN t.vehicleid IS NOT NULL THEN 'Train'
              ELSE 'Unknown' END AS vehicle_type,
         b.bustype, t.carriagecount, t.traintype
  FROM sc_vehicle v
  LEFT JOIN sc_bus   b ON b.vehicleid = v.vehicleid
  LEFT JOIN sc_train t ON t.vehicleid = v.vehicleid
) s
ON (d.vehicle_id_bk = s.vehicleid)
WHEN MATCHED THEN UPDATE SET
  d.plate_no       = s.plateno,
  d.capacity       = s.capacity,
  d.vehicle_type   = s.vehicle_type,
  d.bus_type       = s.bustype,
  d.carriage_count = s.carriagecount,
  d.train_type     = s.traintype
WHEN NOT MATCHED THEN INSERT (vehicle_id_bk, plate_no, capacity, vehicle_type, bus_type, carriage_count, train_type)
VALUES (s.vehicleid, s.plateno, s.capacity, s.vehicle_type, s.bustype, s.carriagecount, s.traintype);

-- DRIVER
MERGE INTO wh_d_driver d
USING (
  SELECT s.staffid, s.name
  FROM sc_staff s JOIN sc_driver dr ON dr.staffid = s.staffid
) s
ON (d.driver_id_bk = s.staffid)
WHEN MATCHED THEN UPDATE SET d.driver_name = s.name
WHEN NOT MATCHED THEN INSERT (driver_id_bk, driver_name) VALUES (s.staffid, s.name);

-- PASSENGER
MERGE INTO wh_d_passenger d
USING (SELECT * FROM sc_passenger) s
ON (d.passenger_id_bk = s.passengerid)
WHEN MATCHED THEN UPDATE SET
  d.name   = s.name,
  d.email  = s.email,
  d.contact= s.contact
WHEN NOT MATCHED THEN INSERT (passenger_id_bk, name, email, contact)
VALUES (s.passengerid, s.name, s.email, s.contact);

-- TICKET TYPE
MERGE INTO wh_d_ticket_type d
USING (SELECT DISTINCT type FROM sc_ticket) s
ON (d.ticket_type_name = s.type)
WHEN NOT MATCHED THEN INSERT (ticket_type_name) VALUES (s.type);

-- LOCATION + STATION
MERGE INTO wh_d_location l
USING (SELECT DISTINCT NULL AS city, location AS region, NULL AS state FROM sc_station) s
ON (NVL(l.city,'*') = NVL(s.city,'*') AND NVL(l.region,'*') = NVL(s.region,'*') AND NVL(l.state,'*') = NVL(s.state,'*'))
WHEN NOT MATCHED THEN INSERT (city, region, state) VALUES (s.city, s.region, s.state);

MERGE INTO wh_d_station d
USING (
  SELECT s.stationid, s.name, l.location_key
  FROM sc_station s
  JOIN wh_d_location l ON l.region = s.location AND l.city IS NULL AND l.state IS NULL
) s
ON (d.station_id_bk = s.stationid)
WHEN MATCHED THEN UPDATE SET d.station_name = s.name, d.location_key = s.location_key
WHEN NOT MATCHED THEN INSERT (station_id_bk, station_name, location_key)
VALUES (s.stationid, s.name, s.location_key);

COMMIT;

INSERT INTO wh_fact_ticket (
  ticket_id_bk, issue_date_key, trip_date_key, pay_date_key,
  route_key, vehicle_key, driver_key, passenger_key, ticket_type_key,
  ticket_price, amount_paid, payment_delay_days
)
SELECT
  t.ticketid,
  did.date_key,
  dtd.date_key,
  dpd.date_key,
  dr.route_key,
  dv.vehicle_key,
  dd.driver_key,
  dp.passenger_key,
  dtt.ticket_type_key,
  t.price,
  NVL(p.amount,0),
  CASE WHEN p.paydate IS NULL THEN NULL ELSE (p.paydate - t.issuedate) END
FROM sc_ticket t
JOIN sc_trip tr            ON tr.tripid = t.tripid
JOIN wh_d_route    dr      ON dr.route_id_bk   = tr.routeid
JOIN wh_d_vehicle  dv      ON dv.vehicle_id_bk = tr.vehicleid
JOIN wh_d_driver   dd      ON dd.driver_id_bk  = tr.driverid
JOIN wh_d_passenger dp     ON dp.passenger_id_bk = t.passengerid
JOIN wh_d_ticket_type dtt  ON dtt.ticket_type_name = t.type
JOIN wh_d_date did         ON did.full_date = t.issuedate
JOIN wh_d_date dtd         ON dtd.full_date = tr.tripdate
LEFT JOIN sc_payment p     ON p.ticketid = t.ticketid
LEFT JOIN wh_d_date dpd    ON dpd.full_date = p.paydate
LEFT JOIN wh_fact_ticket f ON f.ticket_id_bk = t.ticketid
WHERE f.ticket_id_bk IS NULL;

COMMIT;


MERGE INTO wh_fact_ticket f
USING (
  SELECT
    t.ticketid,
    p.amount,
    p.paydate,
    (CASE WHEN p.paydate IS NULL THEN NULL ELSE (p.paydate - t.issuedate) END) AS delay_days
  FROM sc_ticket t
  LEFT JOIN sc_payment p ON p.ticketid = t.ticketid
) s
ON (f.ticket_id_bk = s.ticketid)
WHEN MATCHED THEN UPDATE SET
  f.amount_paid        = NVL(s.amount,0),
  f.pay_date_key       = (SELECT d.date_key FROM wh_d_date d WHERE d.full_date = s.paydate),
  f.payment_delay_days = s.delay_days;

COMMIT;

-----4(c) Fact Table Update – Between Star1 and Star2

MERGE INTO wh_f_route_day d
USING (
  WITH ticket_agg AS (
    SELECT ft.trip_date_key AS date_key,
           ft.route_key,
           COUNT(*)                    AS tickets_issued,
           SUM(ft.ticket_price)        AS total_revenue,
           SUM(NVL(ft.amount_paid,0))  AS total_paid,
           ROUND( CASE WHEN COUNT(*)=0 THEN 0
                       ELSE SUM(ft.ticket_price)/COUNT(*) END, 2 ) AS avg_fare
    FROM wh_fact_ticket ft
    GROUP BY ft.trip_date_key, ft.route_key
  ),
  trip_agg AS (
    SELECT dd.date_key,
           dr.route_key,
           COUNT(*)                  AS trips_run,
           SUM(NVL(dv.capacity,0))  AS sum_capacity
    FROM sc_trip tr
    JOIN wh_d_date   dd ON dd.full_date    = tr.tripdate
    JOIN wh_d_route  dr ON dr.route_id_bk  = tr.routeid
    JOIN wh_d_vehicle dv ON dv.vehicle_id_bk = tr.vehicleid
    GROUP BY dd.date_key, dr.route_key
  )
  SELECT COALESCE(t.date_key, ta.date_key)  AS date_key,
         COALESCE(t.route_key, ta.route_key) AS route_key,
         NVL(ta.tickets_issued,0)            AS tickets_issued,
         NVL(ta.total_revenue,0)             AS total_revenue,
         NVL(ta.total_paid,0)                AS total_paid,
         NVL(ta.avg_fare,0)                  AS avg_fare,
         NVL(t.trips_run,0)                  AS trips_run,
         NVL(t.sum_capacity,0)               AS sum_capacity,
         CASE WHEN NVL(t.sum_capacity,0)=0 THEN NULL
              ELSE ROUND(NVL(ta.tickets_issued,0)/t.sum_capacity,4) END AS load_factor
  FROM trip_agg t
  FULL OUTER JOIN ticket_agg ta
    ON ta.date_key = t.date_key AND ta.route_key = t.route_key
) s
ON (d.date_key = s.date_key AND d.route_key = s.route_key)
WHEN MATCHED THEN UPDATE SET
  d.tickets_issued = s.tickets_issued,
  d.total_revenue  = s.total_revenue,
  d.total_paid     = s.total_paid,
  d.avg_fare       = s.avg_fare,
  d.trips_run      = s.trips_run,
  d.sum_capacity   = s.sum_capacity,
  d.load_factor    = s.load_factor
WHEN NOT MATCHED THEN INSERT (
  date_key, route_key, tickets_issued, total_revenue, total_paid, avg_fare, trips_run, sum_capacity, load_factor
) VALUES (
  s.date_key, s.route_key, s.tickets_issued, s.total_revenue, s.total_paid, s.avg_fare, s.trips_run, s.sum_capacity, s.load_factor
);
COMMIT;


















