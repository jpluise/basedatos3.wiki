/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package controllers;

import java.io.IOException;
import java.io.PrintWriter;
import javax.servlet.ServletException;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

/**
 *
 * @author T-101
 */
public class ServletAutentiar extends HttpServlet {

  
    protected void doPost(HttpServletRequest request, HttpServletResponse response) //metodo dopost lo tiene HttpServlet . 2 parametros  request hacia adentro y response es hacia adentro
            throws ServletException, IOException {
        response.setContentType("text/html;charset=UTF-8");
   
        PrintWriter out = response.getWriter();
        out.println("Este es un servlet con el metodo post");
            }
   }
       