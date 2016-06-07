User Model

    User: {
      id: UUID,
      email: String,
      name: String,           (first and last name will all be 1 label for MVP1)
      password: String,       (hashed)
      locked: Boolean,        (if they tried to log in too many times)
      lastLogin: Date,        (the date of their last login)
      lastUpdatedBy: String,  (User.id of the person who updated the profile last)
      lastUpdated: Date,      (the date of their last profile update)
      
    }


Scavenger Model

    Scavenger: {
      
    }