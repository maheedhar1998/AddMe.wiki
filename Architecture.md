## DB Schema
  * Authentication 
     * Id: string
     * Email: string
     * Password: string
     
  * Users
    * user_id : string
      * Id: string
      * Name: string
      * Username: string
      * Email: string   
      * PhoneNumber: int
      * DOB: Date
      * Photo: string
      * Socials: []
         * type: string
         * profile: string
         * sAccounts: []
            *  id_push: string
            * user: string
            * url: string
      * Contacts []
         * Id: string
         * Name: string
         * Username: string
         * Email: string   
         * PhoneNumber: int
         * DOB: Date
         * Photo: string 
         * AccessSocials: []
            * type: string
            * profile: string
            * sAccounts: []
                *  id_push: string
                * user: string
                * url: string
      * QR: []
        * q_id: string
        * u_id: string
        * Email: string   
        * PhoneNumber: int
        * DOB: Date
        * Socials: []
          * type: string
          * profile: string
          * sAccounts: []
            *  id_push: string
            * user: string
            * url: string

## Maintaining State
* Our app will maintain state to determine if user is logged in or not. This will be done in memory.

## Queries
   * Create User(Auth) - uses Authorization table
   * Get User Information
   * Get User Socials
   * Get User Contacts
   * Get QR Data
   * Get Contact Socials
   * Update User Information
   * Update User Socials
   * Update User Contacts
   * Put QR Data
   * Put User Information
   * Put User Socials
   * Put User Contacts
   * Delete User
   * Delete User Social
   * Delete User Contact

# Views and UML
![Milestone 8_ Architecture-7](https://user-images.githubusercontent.com/4536756/67170659-5e4dd280-f381-11e9-87e0-3c5bd9889a26.jpg)
![Milestone 8_ Architecture-6](https://user-images.githubusercontent.com/4536756/67170660-5e4dd280-f381-11e9-8bfc-4793ad7fb586.jpg)
![Milestone 8_ Architecture-5](https://user-images.githubusercontent.com/4536756/67170661-5e4dd280-f381-11e9-869e-7928dd2dd7d0.jpg)
![Milestone 8_ Architecture-4](https://user-images.githubusercontent.com/4536756/67170662-5e4dd280-f381-11e9-942c-98c6a884a177.jpg)
![Milestone 8_ Architecture-3](https://user-images.githubusercontent.com/4536756/67170663-5e4dd280-f381-11e9-89af-913909ac6ae7.jpg)
![Milestone 8_ Architecture-13](https://user-images.githubusercontent.com/4536756/67170664-5ee66900-f381-11e9-9f5b-95d3b274a4bf.jpg)
![Milestone 8_ Architecture-12](https://user-images.githubusercontent.com/4536756/67170665-5ee66900-f381-11e9-909f-568908cc782e.jpg)
![Milestone 8_ Architecture-11](https://user-images.githubusercontent.com/4536756/67170666-5ee66900-f381-11e9-9f5e-e7388230a0fa.jpg)
![Milestone 8_ Architecture-2](https://user-images.githubusercontent.com/4536756/67170667-5ee66900-f381-11e9-9ece-7f5b0cc6cf6d.jpg)
![Milestone 8_ Architecture](https://user-images.githubusercontent.com/4536756/67170668-5ee66900-f381-11e9-96ac-f45ed1213fda.jpg)
![Milestone 8_ Architecture-10](https://user-images.githubusercontent.com/4536756/67170669-5ee66900-f381-11e9-9a13-9b872882b73a.jpg)
![Milestone 8_ Architecture-9](https://user-images.githubusercontent.com/4536756/67170670-5ee66900-f381-11e9-9f44-b488cd43f901.jpg)
![Milestone 8_ Architecture-8](https://user-images.githubusercontent.com/4536756/67170671-5ee66900-f381-11e9-9b9f-ffcc96ee29cb.jpg)
![UMLDiagram](https://user-images.githubusercontent.com/4536756/67170727-bbe21f00-f381-11e9-8c46-9b4bafd13adc.jpg)
