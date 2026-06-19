<!-- Auth -->
/auth
POST /auth/login
POST /auth/logout
GET  /auth/me

/users
GET    /users
POST   /users
GET    /users/:id
PATCH  /users/:id

/vendors
GET    /vendors
POST   /vendors
GET    /vendors/:id
PATCH  /vendors/:id

/complaints
GET    /complaints
POST   /complaints
GET    /complaints/:id
PATCH  /complaints/:id


<!-- Workflow endpoints -->
POST /complaints/:id/assign
POST /complaints/:id/start-work
POST /complaints/:id/complete-work
POST /complaints/:id/verify
POST /complaints/:id/close

<!-- Supporting endpoints -->
POST /complaints/:id/updates
GET  /complaints/:id/updates
POST /complaints/:id/attachments
GET  /complaints/:id/history

<!-- Dashboard endpoints -->
GET /dashboard/summary
GET /dashboard/open-complaints
GET /dashboard/overdue-complaints
GET /dashboard/complaints-by-category
GET /dashboard/vendor-performance
GET /dashboard/sla-performance

