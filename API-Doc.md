```
openapi: 3.0.4
info:
  title: Reddit CDE API
  description: |-
    Revature CDE API.

  contact:
    email: kyle.plummer@revature.com
  version: 0.1 alpha
servers:
  - url: https://revature.com
tags:
  - name: apprequest
    description: Access an environment
    externalDocs:
      description: Find out more
      url: http://revature.com
  - name: user
    description: Access a user resource
    externalDocs:
      description: Find out more
      url: http://revature.com
paths:
  /env:
    post:
      tags:
        - apprequest
      summary: Request a new environment
      description:  Request a new environment
      operationId: apprequest
      parameters:
        - in: header
          name: Token
          schema:
            type: string
            format: token
          required: true
      requestBody:
        description: Request a new environment
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/env_data'
        required: true
      responses:
        '200':
          description: Ok!
        '401':
          description: No login
        '403':
          description: Invalid Login
      security: 
        - revature_sso:
  /env/{envId}:
    put:
      tags:
        - apprequest
      summary: Theia state change
      description:  Send a heartbeat or state change request to an environment
      operationId: theiaStateChange
      parameters:
        - in: path
          name: envId
          schema:
            type: string
            format: 45a1b749-f6aa-4f14-bc16-35c30e9d551c
          required: true
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/state_change'
      responses:
        '200':
          description: Ok!
    delete:
      tags:
        - apprequest
      summary: Theia state change
      description:  Send a heartbeat or state change request to an environment
      operationId: appterminate
      parameters:
      responses:
        '200':
          description: Ok!
  /user:
    get:
      tags:
        - user
      summary: Access a user resource
      description:  Access a user resource
      operationId: getuser
      parameters:
      responses:
    post:
      tags:
        - user
      summary: Access a user resource
      description:  Access a user resource
      operationId: postuser
      parameters:
      responses:
    put:
      tags:
        - user
      summary: Access a user resource
      description:  Access a user resource
      operationId: putuser
      parameters:
      responses:
    delete:
      tags:
        - user
      summary: Access a user resource
      description:  Access a user resource
      operationId: deleteuser
      parameters:
      responses:
  /image:
    get:
      tags:
        - user
      summary: Access an image resource
      description:  Access an image resource
      operationId: getimage
      parameters:
      responses:
    post:
      tags:
        - user
      summary: Access an image resource
      description:  Access an image resource
      operationId: postimage
      parameters:
      responses:
    put:
      tags:
        - user
      summary: Access an image resource
      description:  Access an image resource
      operationId: putimage
      parameters:
      responses:
    delete:
      tags:
        - user
      summary: Access an image resource
      description:  Access an image resource
      operationId: deleteimage
      parameters:
      responses:
  /scripts:
    get:
      tags:
        - user
      summary: Access a script resource
      description:  Access a script resource
      operationId: getscript
      parameters:
      responses:
    post:
      tags:
        - user
      summary: Access a script resource
      description:  Access a script resource
      operationId: postscript
      parameters:
      responses:
    put:
      tags:
        - user
      summary: Access a script resource
      description:  Access a script resource
      operationId: putscript
      parameters:
      responses:
    delete:
      tags:
        - user
      summary: Access a script resource
      description:  Access a script resource
      operationId: deletescript
      parameters:
      responses:

components:
  schemas:
    env_data:
      type: object
      properties:
        userId:
          type: string
          format: UUID
          example: 45a1b749-f6aa-4f14-bc16-35c30e9d551c
        activityId:
          type: string
          format: UUID
          example: 45a1b749-f6aa-4f14-bc16-35c30e9d551c
    state_change:
      type: object
      properties:
        environmentId:
          type: string
          format: UUID
          example: 45a1b749-f6aa-4f14-bc16-35c30e9d551c
        change:
          type: object
  securitySchemes:
    revature_sso:
      type: oauth2
      flows:
        implicit:
          authorizationUrl: ??
          scopes:
            
security:
  - revature_sso:
```