## Introduction

In your business domain objects, you can either have a single field as the primary key or you can have a composite key consists of multiple fields. In this quick tutorial, you'll learn how to use multiple fields as the primary key in your Spring Boot application.

## Domain Model

To demonstrate this with an example, we'll use the Course-Tracker example we have used in all our techniques. In the examples so far, we've used ID as the primary key. In this example, we'll use the id and name of a course as the primary key.

## @Embeddable and @EmbeddedId 

The @Embeddable annotation on a class represents the class as a composite primary key. This key is then embedded in the entity class as the composite primary key by using the @EmbeddedId annotation on a field of the @Embeddable type.

## Example

Let us create the CourseId class consists of id and name.

`package com.manning.sbip.ch03.model;

import javax.persistence.*;
import java.io.Serializable;

@Embeddable
public class CourseId implements Serializable {

    @Column(name = "ID")
    private long id;

    @Column(name = "NAME")
    private String name;

    public CourseId() {
    }

    public CourseId(long id, String name) {
        this.id = id;
        this.name = name;
    }
}
`