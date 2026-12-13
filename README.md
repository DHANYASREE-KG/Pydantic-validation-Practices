# 🐍 Pydantic – Learning and Practice

## 📌 About This Repository

This repository contains my learning journey and hands-on practice with **Pydantic in Python**.

I am learning Pydantic from the fundamentals to advanced concepts, with practical Python examples for each topic.

The main goal is to understand how Pydantic works and how it helps in data validation, data handling, and building Python applications.

## 🎯 Learning Objectives

- Understand Pydantic and its importance.
- Create models using `BaseModel`.
- Perform data validation.
- Work with different data types and fields.
- Create custom validators.
- Handle validation errors.
- Convert models into dictionaries and JSON.
- Work with nested models and complex data.
- Generate and understand JSON Schema.
- Use Pydantic models as data contracts.

## 📚 Learning Topics

### 1. Introduction to Pydantic
- What is Pydantic?
- Why do we use Pydantic?
- Features and advantages.
- Pydantic vs Python dataclasses.
- Pydantic vs normal Python validation.

### 2. Installation and Setup
- Installing Pydantic.
- Importing `BaseModel`.
- Creating your first Pydantic model.
- Understanding Pydantic V2.

### 3. BaseModel
- What is BaseModel?
- Creating models using BaseModel.
- Defining fields and data types.
- Creating objects from models.
- Accessing model attributes.
- Understanding model instances.

### 4. Data Types and Field Validation
- Basic data types (`int`, `str`, `float`, `bool`).
- Optional fields.
- Default values.
- Lists and dictionaries.
- Nested models.
- Type validation.
- Required and optional fields.

### 5. Field() Function
- What is `Field()`?
- Setting default values.
- Minimum and maximum values.
- String length validation.
- Numeric constraints.
- Field descriptions and examples.

### 6. Custom Validators
- What are validators?
- `@field_validator`
- `@model_validator`
- Before validation (`mode='before'`).
- After validation (`mode='after'`).
- Validating multiple fields together.
- Raising validation errors.

### 7. Model Validation and Error Handling
- How Pydantic validates incoming data.
- `ValidationError`.
- Handling invalid data using `try-except`.
- Understanding validation error messages.
- Handling missing fields.
- Handling incorrect data types.

### 8. Model Serialization and Conversion
- `model_dump()`.
- `model_dump_json()`.
- `model_validate()`.
- `model_validate_json()`.
- Converting models into dictionaries.
- Converting models into JSON.

### 9. Nested Models and Complex Data
- Creating nested Pydantic models.
- Lists of models.
- Dictionaries inside models.
- Validating complex JSON structures.
- Working with multiple related records.

### 10. JSON Schema
- What is JSON Schema?
- Generating JSON Schema using `model_json_schema()`.
- Understanding schema properties.
- Required vs optional fields.
- Field descriptions.
- Using Pydantic models as data contracts.

## ⚙️ Installation

```bash
pip install pydantic
```

## 💻 Technologies Used

- Python
- Pydantic V2
- Google Collab

```

## 🎓 Learning Outcome

By completing these topics, I aim to gain practical knowledge of Pydantic and understand how to validate, structure, and manage data efficiently in Python applications.

---

**Learning by Doing | Python | Pydantic V2** 🐍

**Keep Learning. Keep Practicing. Keep Growing! 🚀**
