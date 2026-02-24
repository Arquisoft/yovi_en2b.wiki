# Minute: 02/24/2026

Duration: 11:00 - 12:50 | Scribe: @clubserg

## Attendance
- Rafael Álvarez Iglesias | @UO294786
- Marcos Losada García | @losadgm
- Marcos Rodríguez Fernández | @Cuitoss
- Sergio Fernández-Miranda Longo | @clubserg

## 1. Work assignment
- Discussion: We discussed how to distribute the workload between members.

## 2. Tasks to do

### Game API (Rafael)
- POST PlaceMove()
- StartGame(Config config)
  gameService.InitializeBoard(size);
  gameService.setTime(...);
  gameService.setPlayer1(...);
  gameService.setPlayer2(...);
- Surrender()
- Comments()

### Game Backend
- Backend implementation using Express

### Database
- Store game statistics per user (Marcos)
  (match_id, user_id, win/lose, configuration, remaining_time)

### Frontend (functional)
- Core game functionality
- Login/Register (Losada)
- Settings (dark mode) optional (Sergio)
- Game mode selection panel
  - Time configuration
  - Board size
  - Difficulty (Sergio)
- Multiplayer optional
- Statistics panel (Sergio)
- Chess-style time per user (10 min)
- Game selection panel (Marcos)

## Next meeting
Date: 03/03/2026