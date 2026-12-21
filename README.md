package carrentalsystem;

import java.io.*;
import java.nio.file.*;
import java.util.*;

public class CarRentalSystem {

    interface Rentable {
        boolean isAvailable();
        double calculateRentalCost(int days);
        void rentVehicle(Customer customer, int days);
        void returnVehicle();
    }

    static class Customer {
        private final String customerId;
        private final String name;
        private final String licenseNumber;

        Customer(String customerId, String name, String licenseNumber) {
            this.customerId = customerId;
            this.name = name;
            this.licenseNumber = licenseNumber;
        }

        String getCustomerId() { return customerId; }
        String getName() { return name; }
        String getLicenseNumber() { return licenseNumber; }
    }

    static abstract class Vehicle implements Rentable {
        private final String vehicleId;
        private final String brand;
        private final String model;
        private final int year;
        private final double dailyRate;
        private boolean available = true;
        private Customer currentRenter;

        protected Vehicle(String vehicleId, String brand, String model, int year, double dailyRate) {
            this.vehicleId = vehicleId;
            this.brand = brand;
            this.model = model;
            this.year = year;
            this.dailyRate = dailyRate;
        }

        String getVehicleId() { return vehicleId; }
        String getBrand() { return brand; }
        String getModel() { return model; }
        int getYear() { return year; }
        double getDailyRate() { return dailyRate; }
        Customer getCurrentRenter() { return currentRenter; }
        void setAvailable(boolean available) { this.available = available; }

        @Override
        public boolean isAvailable() { return available; }

        @Override
        public void rentVehicle(Customer customer, int days) {
            if (!available) {
                throw new IllegalStateException("Vehicle " + vehicleId + " is already rented.");
            }
            if (days <= 0) {
                throw new IllegalArgumentException("Rental days must be positive.");
            }
            this.available = false;
            this.currentRenter = customer;
        }

        @Override
        public void returnVehicle() {
            this.available = true;
            this.currentRenter = null;
        }

        abstract String getCategory();
        abstract String toFileString();

        @Override
        public String toString() {
            return String.format("[%s] %s | %d %s %s | PKR %.0f/day | %s",
                    vehicleId, getCategory(), year, brand, model, dailyRate,
                    available ? "Available" : "Rented");
        }
    }

    static class Car extends Vehicle {
        private final int seats;
        private final Engine engine;

        Car(String vehicleId, String brand, String model, int year, double dailyRate,
            int seats, int horsepower, String fuelType) {
            super(vehicleId, brand, model, year, dailyRate);
            this.seats = seats;
            this.engine = new Engine(horsepower, fuelType);
        }

        @Override
        public double calculateRentalCost(int days) { return days * getDailyRate(); }

        @Override
        public String getCategory() { return "Car"; }

        @Override
        public String toFileString() {
            return String.join("|", "CAR", getVehicleId(), getBrand(), getModel(),
                    String.valueOf(getYear()), String.valueOf(getDailyRate()),
                    String.valueOf(isAvailable()), String.valueOf(seats),
                    String.valueOf(engine.horsepower), engine.fuelType);
        }

        class Engine {
            private final int horsepower;
            private final String fuelType;

            Engine(int horsepower, String fuelType) {
                this.horsepower = horsepower;
                this.fuelType = fuelType;
            }
        }
    }

    static class SUV extends Vehicle {
        private final double surchargePerDay;

        SUV(String vehicleId, String brand, String model, int year, double dailyRate, double surchargePerDay) {
            super(vehicleId, brand, model, year, dailyRate);
            this.surchargePerDay = surchargePerDay;
        }

        @Override
        public double calculateRentalCost(int days) { return days * (getDailyRate() + surchargePerDay); }

        @Override
        public String getCategory() { return "SUV"; }

        @Override
        public String toFileString() {
            return String.join("|", "SUV", getVehicleId(), getBrand(), getModel(),
                    String.valueOf(getYear()), String.valueOf(getDailyRate()),
                    String.valueOf(isAvailable()), String.valueOf(surchargePerDay));
        }
    }

    static class Motorcycle extends Vehicle {
        private final int engineCc;

        Motorcycle(String vehicleId, String brand, String model, int year, double dailyRate, int engineCc) {
            super(vehicleId, brand, model, year, dailyRate);
            this.engineCc = engineCc;
        }

        @Override
        public double calculateRentalCost(int days) { return days * getDailyRate() * 0.9; }

        @Override
        public String getCategory() { return "Motorcycle"; }

        @Override
        public String toFileString() {
            return String.join("|", "MOTO", getVehicleId(), getBrand(), getModel(),
                    String.valueOf(getYear()), String.valueOf(getDailyRate()),
                    String.valueOf(isAvailable()), String.valueOf(engineCc));
        }
    }

    static class RentalRecord {
        private final String recordId;
        private final Vehicle vehicle;
        private final Customer customer;
        private final int days;
        private final double totalAmount;

        RentalRecord(String recordId, Vehicle vehicle, Customer customer, int days) {
            this.recordId = recordId;
            this.vehicle = vehicle;
            this.customer = customer;
            this.days = days;
            this.totalAmount = vehicle.calculateRentalCost(days);
        }

        RentalRecord(String recordId, Vehicle vehicle, Customer customer, int days, double totalAmount) {
            this.recordId = recordId;
            this.vehicle = vehicle;
            this.customer = customer;
            this.days = days;
            this.totalAmount = totalAmount;
        }

        String toFileString() {
            return String.join("|", recordId, vehicle.getVehicleId(), customer.getCustomerId(),
                    customer.getName(), customer.getLicenseNumber(),
                    String.valueOf(days), String.valueOf(totalAmount));
        }

        String summary() {
            return String.format("%s | %s (%s) -> %s | %d days | PKR %.2f",
                    recordId, customer.getName(), customer.getLicenseNumber(),
                    vehicle.getVehicleId(), days, totalAmount);
        }
    }

    static class RentalAgency {
        private final String agencyName;
        private final List<Vehicle> fleet = new ArrayList<>();
        private final List<RentalRecord> records = new ArrayList<>();
        private final Path dataDir = Paths.get("data");
        private final Path vehiclesFile = dataDir.resolve("vehicles.txt");
        private final Path rentalsFile = dataDir.resolve("rentals.txt");

        RentalAgency(String agencyName) {
            this.agencyName = agencyName;
            loadFromFiles();
            if (fleet.isEmpty()) {
                seedDefaultFleet();
                saveToFiles();
            }
        }

        private void seedDefaultFleet() {
            fleet.add(new Car("C-101", "Toyota", "Corolla", 2022, 6500, 5, 138, "Petrol"));
            fleet.add(new Car("C-102", "Honda", "Civic", 2024, 8500, 5, 180, "Petrol"));
            fleet.add(new SUV("S-201", "Hyundai", "Tucson", 2025, 11000, 2000));
            fleet.add(new Motorcycle("M-301", "Honda", "CB150F", 2023, 1800, 150));
        }

        void addVehicle(Vehicle vehicle) {
            fleet.add(vehicle);
            saveToFiles();
        }

        List<Vehicle> getFleet() { return Collections.unmodifiableList(fleet); }
        List<RentalRecord> getRecords() { return Collections.unmodifiableList(records); }
        String getAgencyName() { return agencyName; }

        RentalRecord rent(String vehicleId, Customer customer, int days) {
            Vehicle v = findVehicle(vehicleId);
            v.rentVehicle(customer, days);
            RentalRecord record = new RentalRecord("R-" + (records.size() + 1), v, customer, days);
            records.add(record);
            saveToFiles();
            return record;
        }

        void returnVehicle(String vehicleId) {
            findVehicle(vehicleId).returnVehicle();
            saveToFiles();
        }

        Vehicle findVehicle(String vehicleId) {
            for (Vehicle v : fleet) {
                if (v.getVehicleId().equalsIgnoreCase(vehicleId)) return v;
            }
            throw new NoSuchElementException("Vehicle not found: " + vehicleId);
        }

        void saveToFiles() {
            try {
                Files.createDirectories(dataDir);
                try (PrintWriter out = new PrintWriter(Files.newBufferedWriter(vehiclesFile))) {
                    for (Vehicle v : fleet) out.println(v.toFileString());
                }
                try (PrintWriter out = new PrintWriter(Files.newBufferedWriter(rentalsFile))) {
                    for (RentalRecord r : records) out.println(r.toFileString());
                }
            } catch (IOException e) {
                System.err.println("Save error: " + e.getMessage());
            }
        }

        private void loadFromFiles() {
            if (Files.exists(vehiclesFile)) {
                try (BufferedReader br = Files.newBufferedReader(vehiclesFile)) {
                    String line;
                    while ((line = br.readLine()) != null) {
                        String[] p = line.split("\\|");
                        if (p.length < 8) continue;
                        String type = p[0], id = p[1], brand = p[2], modelName = p[3];
                        int year = Integer.parseInt(p[4]);
                        double rate = Double.parseDouble(p[5]);
                        boolean avail = Boolean.parseBoolean(p[6]);
                        Vehicle v = null;
                        if ("CAR".equals(type) && p.length >= 10) {
                            v = new Car(id, brand, modelName, year, rate,
                                    Integer.parseInt(p[7]), Integer.parseInt(p[8]), p[9]);
                        } else if ("SUV".equals(type)) {
                            v = new SUV(id, brand, modelName, year, rate, Double.parseDouble(p[7]));
                        } else if ("MOTO".equals(type)) {
                            v = new Motorcycle(id, brand, modelName, year, rate, Integer.parseInt(p[7]));
                        }
                        if (v != null) {
                            v.setAvailable(avail);
                            fleet.add(v);
                        }
                    }
                } catch (IOException | NumberFormatException ignored) {}
            }
            if (Files.exists(rentalsFile)) {
                try (BufferedReader br = Files.newBufferedReader(rentalsFile)) {
                    String line;
                    while ((line = br.readLine()) != null) {
                        String[] p = line.split("\\|");
                        if (p.length < 7) continue;
                        try {
                            Vehicle v = findVehicle(p[1]);
                            Customer c = new Customer(p[2], p[3], p[4]);
                            records.add(new RentalRecord(p[0], v, c, Integer.parseInt(p[5]), Double.parseDouble(p[6])));
                        } catch (NoSuchElementException ignored) {}
                    }
                } catch (IOException | NumberFormatException ignored) {}
            }
        }
    }

    public static void main(String[] args) {
        RentalAgency agency = new RentalAgency("Karachi Express Rentals");
        Scanner sc = new Scanner(System.in);

        while (true) {
            System.out.println("\n=== " + agency.getAgencyName() + " ===");
            System.out.println("1. View Fleet");
            System.out.println("2. Rent Vehicle");
            System.out.println("3. Return Vehicle");
            System.out.println("4. Add Car");
            System.out.println("5. View Rental Records");
            System.out.println("6. Save & Exit");
            System.out.print("Choice: ");

            String choice = sc.nextLine().trim();
            try {
                switch (choice) {
                    case "1":
                        for (Vehicle v : agency.getFleet()) System.out.println(v);
                        break;
                    case "2":
                        System.out.print("Vehicle ID: ");
                        String vid = sc.nextLine().trim();
                        System.out.print("Customer Name: ");
                        String name = sc.nextLine().trim();
                        System.out.print("License No: ");
                        String lic = sc.nextLine().trim();
                        System.out.print("Days: ");
                        int days = Integer.parseInt(sc.nextLine().trim());
                        Customer c = new Customer("CU-" + (agency.getRecords().size() + 1), name, lic);
                        RentalRecord rec = agency.rent(vid, c, days);
                        System.out.println("RENTED: " + rec.summary());
                        break;
                    case "3":
                        System.out.print("Vehicle ID to return: ");
                        String rvid = sc.nextLine().trim();
                        agency.returnVehicle(rvid);
                        System.out.println("RETURNED: " + rvid);
                        break;
                    case "4":
                        System.out.print("Vehicle ID (e.g. C-103): ");
                        String id = sc.nextLine().trim();
                        System.out.print("Brand: ");
                        String brand = sc.nextLine().trim();
                        System.out.print("Model: ");
                        String modelName = sc.nextLine().trim();
                        System.out.print("Year: ");
                        int year = Integer.parseInt(sc.nextLine().trim());
                        System.out.print("Daily Rate (PKR): ");
                        double rate = Double.parseDouble(sc.nextLine().trim());
                        agency.addVehicle(new Car(id, brand, modelName, year, rate, 5, 140, "Petrol"));
                        System.out.println("ADDED CAR: " + id);
                        break;
                    case "5":
                        if (agency.getRecords().isEmpty()) {
                            System.out.println("No rental records yet.");
                        } else {
                            for (RentalRecord r : agency.getRecords()) System.out.println(r.summary());
                        }
                        break;
                    case "6":
                        agency.saveToFiles();
                        System.out.println("Saved to data/ folder. Exiting.");
                        return;
                    default:
                        System.out.println("Invalid option.");
                }
            } catch (Exception ex) {
                System.out.println("Error: " + ex.getMessage());
            }
        }
    }
}
