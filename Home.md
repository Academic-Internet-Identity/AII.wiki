Based on your requirements and the provided content, here is a structured template for the project's wiki page:

---

# Academic Internet Identity (AII)

## Video Explain
[![Watch video on Google Drive](https://img.shields.io/badge/Watch%20video%20on-Google%20Drive-blue)](https://drive.google.com/file/d/1mDyerCRnwNef42G6no_yHTnjErZAGBCR/view?usp=drivesdk)  
[![Play video](https://img.icons8.com/ios/452/play--v1.png)](https://drive.google.com/file/d/1mDyerCRnwNef42G6no_yHTnjErZAGBCR/view?usp=drivesdk)

## Description

The AII (Academic Internet Identity) is a school management platform developed to streamline user, subject, and schedule management at the Universidad Tecnológica Metropolitana de Aguascalientes (UTMA), with potential for broader application. The platform manages profiles for students, administrative staff, and teachers and includes functionalities for data retrieval through HTTP API calls to external services.

## Features

- **Role-Based User Management:** Registration and profile management for students, administrators, and teachers.
- **Subject and Schedule Management:** Creation and assignment of subjects to groups and teachers, and scheduling for academic periods.
- **Group Management:** Create and organize groups with specific subjects.
- **API Integration:** Enables data retrieval from external APIs for added functionality.
- **Secure Payments:** Payment handling within the platform using secure ICP tokens.
- **File Management:** Users can upload, share, and delete files according to their role.
- **Request Processing:** Facilitates academic and administrative request initiation and tracking.
- **Admin Panel:** Allows administrators to approve registrations and manage platform services.
- **UI:** Built with React for a responsive and user-friendly experience.
- **Backend:** Developed using Motoko on the Internet Computer platform.

## Technologies Used

- **Frontend:** React.js, CSS
- **Backend:** Motoko on Internet Computer
- **Authentication:** Internet Identity

## Environment Setup

### Prerequisites

- Node.js and npm
- DFX (Dfinity SDK)
- Internet Identity configured for local development

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Academic-Internet-Identity/AII.git
   cd AII
   ```

2. **Install frontend dependencies:**
   ```bash
   cd AII_frontend
   npm install
   ```

3. **Verify Mops:**
   - Clone the Mops repository and build the tool:
     ```bash
     git clone https://github.com/ZenVoich/mops.git
     cd mops/cli
     npm install
     npm link
     ```
   - Initialize Mops in your project:
     ```bash
     cd ../../AII
     mops init
     ```
   - Add dependencies:
     ```bash
     mops add base
     mops add Map
     mops install
     ```

4. **Deploy the project:**
   ```bash
   cd ../AII_backend
   dfx start --background
   dfx deploy
   ```

5. **Local deployment adjustments:**
   Update providers in `App.jsx` and agent settings in `UploadFile.jsx` as needed for local deployment.

## Adding an Admin via Terminal

To grant a user administrative privileges, execute the following command, replacing `<USER_PRINCIPAL>` with the user’s principal ID:
```bash
dfx canister call AII_backend agregarAdmin '(principal "<USER_PRINCIPAL>")'
```
> **Note:** Only the deployer can designate admin users through this command.

## Detailed Information on Features

### User Registration and Management
- **Students:** Complete profiles with personal, medical, and contact information.
- **Administrative Staff:** Similar profiles with additional professional data.
- **Teachers:** Profiles with teaching subjects and additional professional data.

### Subject and Schedule Management
- **Groups:** Organize students into groups.
- **Subjects:** Assign subjects to groups and teachers.
- **Schedules:** Assign specific subjects and teachers to time slots.

### API Integration
- Supports API calls to external services for enhanced data management.

### Admin Panel
- **Approvals:** Administrators can approve registration requests.
- **Data Access:** View records of all platform users, groups, and schedules.

## User Interface
- **React.js:** Ensures a responsive and dynamic UI.
- **CSS:** Provides a visually appealing and organized layout.

## Development and Contribution

1. **Setup:** Ensure prerequisites (Node.js, npm, DFX) are installed.
2. **Contributing:**
   - Create a new branch:
     ```bash
     git checkout -b your-branch-name
     ```
   - Commit changes:
     ```bash
     git commit -m "Description of changes"
     ```
   - Push changes and open a Pull Request for review.

### Frequently Asked Questions

- **Restart Development Environment:**  
  ```bash
  dfx stop
  dfx start --background --clean
  ```

- **Check Canister Status:**  
  ```bash
  dfx canister status canister_name
  ```

For more information, visit the [Internet Computer Developer Documentation](https://internetcomputer.org/docs/current/home). 

---

Feel free to copy and paste this into the GitHub Wiki editor as shown in your screenshot. Let me know if you'd like further customization!