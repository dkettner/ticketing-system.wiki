###
## API Specification
###

Unfortunately it is not possible to render the specification inside this wiki.

Please check out the full API specification in a dynamic UI over at [Swagger](https://app.swaggerhub.com/apis-docs/dkettner/ticketing-system/0.2.0).

<br>

###
## Changing Permissions
###

Please read about how permissions work in the dedicated section about [authorization](security#implementing-authorization).

To change the permissions required for a specific task or query, go the application service of the related aggregate. This is where the system checks if a user is allowed to do what they want to do.
Change the specified condition in the @PreAuthorize annotation to adjust the required permissions. Beware of the twisted syntax of [SpEL](https://docs.spring.io/spring-framework/docs/3.2.x/spring-framework-reference/html/expressions.html).

In this example we will change the required permission for changing the details (name and description) of a project. The code below shows that normally only project admins are allowed to patch a project. 

```
@PreAuthorize("hasAuthority('ROLE_PROJECT_ADMIN_'.concat(#id))")
public void patchProjectById(UUID id, ProjectPatchDto projectPatchDto) {
    projectDomainService.patchProjectById(
        id,
        projectPatchDto.getName(),
        projectPatchDto.getDescription()
    );
}
```

To also enable regular project members to patch a project, we will first change the 'hasAuthority'-directive to its plural counterpart 'hasAnyAuthority'. Then we will add 'ROLE_PROJECT_MEMBER_XXXXXX' to the list of possible authorities. This should look like this:

```
@PreAuthorize("hasAnyAuthority(" +
    "'ROLE_PROJECT_ADMIN_'.concat(#id), " +
    "'ROLE_PROJECT_MEMBER_'.concat(#id))")
public void patchProjectById(UUID id, ProjectPatchDto projectPatchDto) {
    projectDomainService.patchProjectById(
        id,
        projectPatchDto.getName(),
        projectPatchDto.getDescription()
    );
}
```

In theory it is possible to build a complex condition with multiple checks completely independent of authorities and roles. But debugging these conditions can quickly become a nightmare so try to keep it simple by checking for specific roles. You could also add new membership roles if the already existing ones do not cover your needs.

<br>

###
## Adding Membership Roles
###

Please read about how permissions work in the dedicated section about [authorization](security#implementing-authorization).

Depending on your use case you may need additional roles to differentiate more between users. This allows for more flexible conditions in the @PreAuthorize annotions (see above). 

To add a new role with the identifier 'LEAD', just modify the Role enum (/membership/domain/Role.java).

Before:

```
public enum Role {
    MEMBER,
    ADMIN;
}
```

After:

```
public enum Role {
    MEMBER,
    LEAD,
    ADMIN;
}
```

**That is actually all you need to do. The new authority will be called 'ROLE_PROJECT_LEAD_XXXXXXXXXXX' with the UUID of the project at the end.**

To learn more about this keep on reading. 

<br>

###
## Adding Authorities Unrelated To Memberships
###

Please read about how permissions work in the dedicated section about [authorization](security#implementing-authorization).

First you need to understand how memberships generate authorities:

The membership entity (/membership/domain/Membership.java) implements the _GrantedAuthority_-Interface. This interface requires a getAuthority() method as shown below. On authorization (which happens on every request) each membership of a user generates an authority. The syntax requires that all authorities start with 'ROLE_'.

```
@Override
public String getAuthority() {
    return  "ROLE_" +
            "PROJECT_" +
            this.role.toString() + "_" +
            this.projectId.toString();
}
```

So the prefix will always be 'ROLE_PROJECT_' with the name of the enum and the UUID of the project at the end. 

To add a completely different authority which has nothing to do with membership roles, you (currently) need to change the following method in the user domain service (/user/domain/UserDomainService.java):

```
private List<GrantedAuthority> getAllUserAuthoritiesByUserId(UUID id) {
    List<GrantedAuthority> projectAuthorities = membershipDomainService.getProjectAuthoritiesByUserId(id);
    SimpleGrantedAuthority userAuthority = new SimpleGrantedAuthority("ROLE_USER_" + id);

    List<GrantedAuthority> allGrantedAuthorities = new ArrayList<>();
    allGrantedAuthorities.add(userAuthority);
    allGrantedAuthorities.addAll(projectAuthorities);

    return allGrantedAuthorities;
}
```

As you can see, the user domain service generates another authority: 'ROLE_USER_XXXXXXX' with the UUID of the user at the end. This is for cases when the permission to access a resource has nothing to do with memberships and projects. For example a user has to have this authority to delete their own account.

This is just an example but there could be multiple cases where you would want to add additional authorities for users. You would have to add another source that either implements the _GrantedAuthority_-Interface or the _SimpleGrantedAuthority_-Interface to this method.

Note that future iterations will get rid of this dependency between User and Membership as it is clearly a bad smell.

<br>