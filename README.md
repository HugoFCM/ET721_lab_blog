# ET721_lab_blog


This is a very simple django blog app that allows users to create, view, and edit different blog posts.  

Steps:

Part 1

Created Django project blogproject.

Created Django app blog and added it to INSTALLED_APPS.

Part 2

Defined BlogPost model with title, content, created_at, and updated_at.

Ran migrations to create database tables.

Registered BlogPost in admin for easy management.

Created BlogPostForm using Django’s ModelForm.

Enabled creating and editing posts through web forms.

Part 3

Created views for:

Listing all posts

Viewing a single post

Creating a new post

Editing an existing post

Defined URL patterns in blog/urls.py and included them in the main urls.py.

Part 4

Created base.html for layout and navigation.

Created post_list.html, post_detail.html, and post_form.html for listing, viewing, and editing posts.
